# Isolation Proof

This lab proves isolation between tenants at three levels: namespace visibility, CRD scope, and resource consumption.

## Namespace Visibility

Connect to vc-a and list its namespaces:

```bash
vcluster connect vc-a
kubectl get namespaces
```

Expected output:

```
NAME              STATUS   AGE
default           Active   10m
kube-system       Active   10m
kube-public       Active   10m
kube-node-lease   Active   10m
app               Active   5m
```

There is no trace of `ns-b`, `vc-b`, or anything from tenant B. The two virtual clusters have separate API servers, so their objects are structurally invisible to each other — not just policy-filtered.

```bash
vcluster disconnect
```

## CRD Scope

Install a CRD inside vc-a:

```bash
vcluster connect vc-a
kubectl apply -f manifests/simjob-crd.yaml
kubectl get crd simjobs.lab.dev
```

Expected:

```
NAME             CREATED AT
simjobs.lab.dev  2026-07-15T12:00:00Z
```

Disconnect and check the host cluster:

```bash
vcluster disconnect
kubectl get crd simjobs.lab.dev 2>/dev/null || echo "NOT IN HOST"
```

Expected: `NOT IN HOST`

Check vc-b:

```bash
vcluster connect vc-b --namespace ns-b
kubectl get crd simjobs.lab.dev 2>/dev/null || echo "NOT IN vc-b"
vcluster disconnect
```

Expected: `NOT IN vc-b`

On a real shared cluster, CRDs are cluster-scoped. Two tenants installing different versions of the same CRD would collide. Each vCluster has its own API server, so CRDs are completely isolated.

## ResourceQuota

Apply resource quotas on both host namespaces. Because synced pods land in the host namespace, a quota there acts as a hard ceiling the tenant cannot bypass:

```bash
kubectl apply -f manifests/quotas.yaml
```

Trigger the quota from inside vc-a. First add resource requests so the quota enforcer can count the pods:

```bash
vcluster connect vc-a
kubectl -n app patch deployment workload-a --type=merge -p '{
  "spec":{"template":{"spec":{"containers":[{
    "name":"nginx",
    "resources":{
      "requests":{"cpu":"200m","memory":"128Mi"},
      "limits":{"cpu":"200m","memory":"128Mi"}
    }
  }]}}}}'
```

Scale past the pod limit:

```bash
kubectl -n app scale deployment workload-a --replicas=20
sleep 5
kubectl -n app get pods | tail -5
```

Some pods are `Pending`. Check why:

```bash
kubectl -n app describe replicaset -l app=workload-a | grep -A3 "FailedCreate"
```

Expected:

```
FailedCreate ... Error creating: pods "workload-a-xxx" is forbidden:
exceeded quota: tenant-cap, requested: pods=1, used: pods=10, limited: pods=10
```

Reset the replica count:

```bash
kubectl -n app scale deployment workload-a --replicas=2
vcluster disconnect
```

## RBAC — cluster-admin Scoped to the vCluster

Inside vc-a, create a service account and bind `cluster-admin` to it:

```bash
vcluster connect vc-a
kubectl create serviceaccount lead -n app
kubectl create clusterrolebinding lead-admin \
  --clusterrole=cluster-admin \
  --serviceaccount=app:lead
vcluster disconnect
```

From the host, verify the same service account has no privileges:

```bash
kubectl auth can-i '*' '*' \
  --as="system:serviceaccount:app:lead" \
  --all-namespaces
```

Expected: `no`

`cluster-admin` inside a vCluster means admin power inside that virtual cluster only. The host cluster does not know about it.

---

Previous: [Tenant B — Helm Creation](04-tenant-b.md) | Next: [Network Policy](06-network-policy.md)
