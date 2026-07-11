# Tenant B — Helm Creation

Tenant B (`vc-b`) is created using `helm install` directly. This shows that vCluster is a standard Helm chart — any GitOps pipeline that can run `helm install` can manage virtual clusters. It also pins to Kubernetes v1.31, which we upgrade in [Lab 7](07-kubernetes-version-upgrade.md).

## Add the Helm Repository

```bash
helm repo add loft-sh https://charts.loft.sh
helm repo update
```

## Create the Host Namespace

The vCluster CLI creates the namespace automatically. With Helm you create it first:

```bash
kubectl create namespace ns-b
```

## Install via Helm

```bash
helm install vc-b loft-sh/vcluster \
  --namespace ns-b \
  --values configs/vc-b.yaml \
```

Wait for the control-plane StatefulSet to be ready:

```bash
kubectl -n ns-b rollout status statefulset/vc-b --timeout=120s
```

Verify both virtual clusters are running:

```bash
vcluster list
```

Expected output:

```
NAME   NAMESPACE   STATUS    VERSION   AGE
vc-a   ns-a        Running   0.32.2    5m
vc-b   ns-b        Running   0.35.1    30s
```

## Connect and Deploy Workload B

```bash
vcluster connect vc-b --namespace ns-b -- bash
```

Verify the Kubernetes version. Because `configs/vc-b.yaml` pins `image.tag: v1.31.9`, the version is upstream Kubernetes — not k3s — even though the host cluster runs k3s:

```bash
kubectl version
```

Expected:

```
Server Version: v1.31.9
```

Deploy the workload:

```bash
kubectl create namespace app
kubectl -n app create deployment workload-b \
  --image=nginx:alpine \
  --replicas=2
kubectl -n app label deployment workload-b tenant=b
kubectl -n app get pods
```

Return to the host:

```bash
vcluster disconnect
exit
```

Verify the cluster vc-b pods from the host:
```bash
kubectl -n ns-b get pods
```

---

Previous: [Tenant A — CLI Creation](03-tenant-a.md) | Next: [Isolation Proof](05-isolation-proof.md)
