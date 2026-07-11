# Tenant A — CLI Creation

Tenant A (`vc-a`) is created using the vCluster CLI. It starts with the K3s distro — the old default before vCluster 0.25 — because we will migrate it to upstream Kubernetes in [Lab 8](08-distro-migration.md). This simulates inheriting a vCluster built on older defaults.

> If you are on vCluster 0.33 or later, k3s is no longer available. Use `configs/vc-a-k8s.yaml` instead and skip Lab 8.

## Create the Virtual Cluster

```bash
vcluster create vc-a \
  --namespace ns-a \
  --values configs/vc-a-k3s.yaml
```

After creation, to switch your kubectl context into the vCluster do:

```bash
ctrl + c
vcluster connect vc-a -n ns-a -- bash
kubectl config current-context
```

Expected output contains `vc-a` and `ns-a`.

Check the Kubernetes version. The k3s distro reports a k3s-suffixed version string:

```bash
kubectl version
kubectl get ns
```

Expected:

```
Server Version: v1.35.0+k3s1
```

## Deploy Workload A

```bash
kubectl create namespace app
kubectl -n app create deployment workload-a \
  --image=nginx:alpine \
  --replicas=2
kubectl -n app label deployment workload-a tenant=a
kubectl -n app get pods
```

## Return to the Host Cluster

```bash
vcluster disconnect
exit #to exit from shell created by bash
```

## Observe the Syncer

The vCluster syncer copies pod objects from inside the virtual cluster down to the host namespace. Look at the host namespace to see both the control-plane pod and the synced workload pods:

```bash
kubectl -n ns-a get pods
```

Expected output:

```
NAME                                   READY   STATUS    AGE
vc-a-0                                 2/2     Running   2m   <- control plane
ns-a-x-app-x-ns-a-xxxxxxxxxx          1/1     Running   1m   <- synced nginx pod
ns-a-x-app-x-ns-a-yyyyyyyyyy          1/1     Running   1m   <- synced nginx pod
```

The pod names are prefixed and mangled by the syncer to avoid naming collisions between tenants sharing the same host namespace pool.

The `Deployment` object exists only inside the vCluster. Only the `Pod` objects that must physically run are synced to the host.

---

Previous: [Infrastructure](02-infrastructure.md) | Next: [Tenant B — Helm Creation](04-tenant-b.md)
