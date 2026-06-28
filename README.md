# vCluster Multi-Tenancy Lab

This lab walks through building a multi-tenant Kubernetes environment using vCluster on a two-node homelab. You will provision two virtual clusters on a single host using different creation methods, prove isolation between tenants at three levels, upgrade Kubernetes versions independently per tenant, migrate a tenant from the K3s distro to upstream Kubernetes, back up and restore a virtual cluster using both vCluster snapshots and Velero, install the vCluster Platform management UI, and connect a second host machine to manage virtual clusters across two nodes from a single control plane.

> **No scripts.** Every step is a manual command so you understand exactly what is happening.

## Labs

1. [Prerequisites](docs/01-prerequisites.md)
2. [Infrastructure](docs/02-infrastructure.md)
3. [Tenant A — CLI Creation](docs/03-tenant-a.md)
4. [Tenant B — Helm Creation](docs/04-tenant-b.md)
5. [Isolation Proof](docs/05-isolation-proof.md)
6. [Network Policy](docs/06-network-policy.md)
7. [Kubernetes Version Upgrade](docs/07-kubernetes-version-upgrade.md)
8. [Distro Migration — K3s to K8s](docs/08-distro-migration.md)
9. [Backup and Restore](docs/09-backup-and-restore.md)
10. [vCluster Platform](docs/10-platform.md)
11. [Multi-Cluster](docs/11-multi-cluster.md)
12. [Cleanup](docs/12-cleanup.md)

## Lab Topology

```
┌──────────────────────────────────────────────────────────────┐
│  vm-x  192.168.101.15  (primary)                              │
│  k3s host cluster + vCluster Platform                        │
│                                                              │
│  ┌─ ns-a ──────────────────┐  ┌─ ns-b ──────────────────┐   │
│  │  vc-a (CLI)             │  │  vc-b (Helm)            │   │
│  │  k3s → k8s v1.31.9      │  │  k8s v1.31.9 → v1.32.3  │   │
│  └─────────────────────────┘  └─────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  vm-y  192.168.101.16  (secondary)                            │
│  k3s host cluster, connected to Platform on vm-x             │
│                                                              │
│  ┌─ ns-c ──────────────────┐                                 │
│  │  vc-c (Platform UI)     │                                 │
│  │  k8s v1.32.3            │                                 │
│  └─────────────────────────┘                                 │
└──────────────────────────────────────────────────────────────┘
```

| Tenant | Namespace | Created via | K8s distro | Lab purpose |
|---|---|---|---|---|
| vc-a | ns-a | CLI | k3s → k8s migration | backup/restore, distro migration |
| vc-b | ns-b | Helm | k8s v1.31 → v1.32 | K8s version upgrade |
| vc-c | ns-c | Platform UI | k8s v1.32 | multi-cluster on vm-y |

## Config Files

```
configs/
  vc-a-k3s.yaml          vc-a initial config (k3s distro)
  vc-a-k8s.yaml          vc-a after migration (k8s distro)
  vc-b.yaml              vc-b initial config (k8s v1.31)
  vc-b-upgraded.yaml     vc-b after upgrade (k8s v1.32)
  vc-c.yaml              vc-c Platform-managed config

manifests/
  quotas.yaml            ResourceQuota for ns-a and ns-b
  netpol.yaml            NetworkPolicy deny-cross-tenant for ns-a and ns-b
  simjob-crd.yaml        CRD used in isolation proof
  stateful-app.yaml      PVC + writer deployment for backup demo
  velero-minio.yaml      MinIO deployment for Velero backend
  vcluster-template.yaml Platform VirtualClusterTemplate
```
