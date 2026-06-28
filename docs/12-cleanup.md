# Cleanup

## Delete Tenant C

```bash
vcluster platform delete vcluster vc-c --project proj-lab
```

## Delete Tenant B

```bash
helm uninstall vc-b --namespace ns-b
kubectl delete namespace ns-b
```

## Delete Tenant A

```bash
vcluster delete vc-a --namespace ns-a --delete-namespace
```

## Uninstall Velero

```bash
velero uninstall --force
kubectl delete namespace velero
```

## Remove MinIO

```bash
kubectl delete namespace velero-storage
```

## Uninstall vCluster Platform

```bash
vcluster platform destroy
```

## Delete the Platform Namespace

```bash
kubectl delete namespace vcluster-platform
```

## Remove k3s from vm-x

```bash
/usr/local/bin/k3s-uninstall.sh
```

## Remove k3s from vm-y

Run on vm-y:

```bash
/usr/local/bin/k3s-uninstall.sh
```

---

Previous: [Multi-Cluster](11-multi-cluster.md)
