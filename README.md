# Multi-Tier Web Application (vProfile) on HA Kubernetes

A production-style Kubernetes deployment of the **vProfile** multi-tier Java web application on a self-managed **High-Availability `kubeadm` cluster** (3 Control Plane nodes + 2 Worker nodes) running on VirtualBox & Vagrant.

## Architecture

```mermaid
flowchart TD
    User["User (Browser)"] -->|"http://192.168.56.50"| LB["MetalLB LoadBalancer<br/>(192.168.56.50)"]
    LB --> Ingress["NGINX Ingress Controller<br/>(Cookie Sticky Sessions)"]
    Ingress --> AppSvc["vproapp-service (ClusterIP :80)"]
    AppSvc --> AppPods["vproapp Deployment (Tomcat 9)<br/>2–4 Replicas (HPA @ 70% CPU)"]

    AppPods -->|"JDBC :3306"| DBSvc["vprodb (Headless Service)"]
    DBSvc --> DBPod["vprodb-0 (MySQL StatefulSet)"]
    DBPod --> PVC["PVC (2Gi · local-path)"]

    AppPods -->|":11211"| MCSvc["vprocache01 (ClusterIP)"]
    MCSvc --> MCPod["vpromc (Memcached)"]

    AppPods -->|"AMQP :15672 → :5672"| RMQSvc["vpromq01 (ClusterIP)"]
    RMQSvc --> RMQPod["vpromq01 (RabbitMQ)"]

    Config["ConfigMap & Secret<br/>(app-config / app-secret)"] -.->|"Env Vars"| DBPod
    Config -.->|"Env Vars"| RMQPod
```

## Cluster & Add-ons

- **Cluster Topology:** 3 Control Planes (`192.168.56.10`–`.12`) + 2 Workers (`192.168.56.20`–`.21`), Kubernetes `v1.30.14`, `containerd`, Flannel CNI (`--iface=enp0s8`).
- **Storage:** Rancher `local-path-provisioner` configured as the default `StorageClass` for dynamic PV provisioning.
- **Load Balancing:** `MetalLB` (`IPAddressPool`: `192.168.56.50-192.168.56.70`, Layer 2 mode).
- **Ingress:** `NGINX Ingress Controller` exposed via MetalLB `LoadBalancer`.
- **Autoscaling Metrics:** `Metrics Server` (with `--kubelet-insecure-tls` for local `kubeadm` certs).

## Project Structure

```text
.
├── 00-addons/
│   └── metallb-config.yaml       # MetalLB IPAddressPool & L2Advertisement
└── vprofile-k8s/
    ├── 00-namespace.yaml         # Isolated 'vprofile' namespace
    ├── 01-config-secret.yaml     # ConfigMap (db-name, rmq-user) & Secret (db-pass, rmq-pass)
    ├── 02-db-statefulset.yaml    # Headless Service + MySQL StatefulSet + 2Gi PVC
    ├── 03-memcached.yaml         # Memcached Deployment & ClusterIP Service
    ├── 04-rabbitmq.yaml          # RabbitMQ Deployment & ClusterIP Service (15672 -> 5672 mapping)
    ├── 05-vproapp.yaml           # Tomcat App Deployment (InitContainers, Probes, HPA) & ClusterIP
    └── 06-ingress.yaml           # NGINX Ingress with cookie-based session affinity
```

## Key Engineering Highlights

- **Stateful Persistence:** Replaced `hostPath` with a `StatefulSet` + `volumeClaimTemplates` (`local-path`) and a `Headless Service` (`clusterIP: None`) so MySQL data survives pod restarts and rescheduling.
- **Dependency Ordering:** `vproapp` uses `busybox` `initContainers` with `nc -z` TCP checks to wait until `vprodb:3306`, `vprocache01:11211`, and `vpromq01:5672` are accepting connections.
- **Health & Resource Management:** Configured `readinessProbe`, `livenessProbe`, and CPU/Memory `requests` & `limits` across every workload.
- **Horizontal Pod Autoscaling:** `vproapp-hpa` (`autoscaling/v2`) scales `vproapp` between `2` and `4` replicas at `70%` target CPU utilization.
- **Multi-Replica Session Handling:** Enabled cookie-based sticky sessions on the Ingress (`vprofile-route`) to support Tomcat's in-memory Spring Security CSRF tokens across multiple replicas.

## Quick Start

### 1. Deploy Cluster Add-ons

```bash
# StorageClass (local-path)
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.37/deploy/local-path-storage.yaml
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# MetalLB
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.8/config/manifests/metallb-native.yaml
kubectl wait --namespace metallb-system --for=condition=ready pod --all --timeout=120s
kubectl apply -f 00-addons/metallb-config.yaml

# NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml
kubectl patch svc ingress-nginx-controller -n ingress-nginx -p '{"spec": {"type": "LoadBalancer"}}'

# Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
```

### 2. Deploy the Application

```bash
kubectl apply -f vprofile-k8s/00-namespace.yaml
kubectl apply -f vprofile-k8s/01-config-secret.yaml
kubectl apply -f vprofile-k8s/02-db-statefulset.yaml
kubectl apply -f vprofile-k8s/03-memcached.yaml
kubectl apply -f vprofile-k8s/04-rabbitmq.yaml
kubectl apply -f vprofile-k8s/05-vproapp.yaml
kubectl apply -f vprofile-k8s/06-ingress.yaml
```

Watch pods until all reach `1/1 Running`:

```bash
kubectl get pods,svc,ingress,hpa -n vprofile
```

Access the application at `http://192.168.56.50`.

## Verification Tests

- **Database Persistence:** Delete the MySQL pod (`kubectl delete pod vprodb-0 -n vprofile`) and confirm registered users remain intact once `vprodb-0` reattaches to its PVC.
- **Autoscaling (HPA):** Generate load and watch `vproapp-hpa` scale replicas from `2` to `4`:
  ```bash
  kubectl run load-test --rm -i --tty --image=busybox:1.36 -n vprofile -- \
    /bin/sh -c "while true; do wget -q -O- http://vproapp-service/login > /dev/null; done"
  ```

## Troubleshooting Notes

1. **Flannel binding to VirtualBox NAT (`10.0.2.15`):** By default, Flannel selected `enp0s3` (NAT), breaking cross-node pod traffic and webhooks. Patched `kube-flannel-ds` with `--iface=enp0s8` so VXLAN traffic uses the `192.168.56.x` host-only network.
2. **403 CSRF Error on Registration/Login:** With `replicas: 2`, round-robin routing sent `GET` and `POST` requests to different Tomcat pods with separate in-memory sessions. Fixed by enabling NGINX Ingress cookie affinity (`nginx.ingress.kubernetes.io/affinity: "cookie"`).
3. **RabbitMQ `AmqpTimeoutException`:** The prebuilt app image targets `vpromq01:15672` for AMQP instead of `5672`. Solved cleanly at the Kubernetes Service layer by mapping Service port `15672` to container `targetPort: amqp` (`5672`).
