# Distro Migration — K3s to K8s

vCluster 0.33 removed the K3s distro. Any virtual cluster still on K3s must be migrated before upgrading to vCluster 0.33 or later. This migration is available from vCluster 0.25.0.

This lab migrates vc-a from the K3s distro to upstream Kubernetes while keeping the same Kubernetes minor version. Workloads and CRDs are preserved.

> This migration is one-way. You cannot migrate back from K8s to K3s.

## Step 1 — Snapshot Before Migrating

```bash
vcluster snapshot create vc-a \
  "container:///data/pre-migration-a.tar.gz" \
  --namespace ns-a

until vcluster snapshot get vc-a \
  "container:///data/pre-migration-a.tar.gz" \
  --namespace ns-a | grep -q "Completed"; do
  echo "waiting..."; sleep 5
done
echo "snapshot ready"
```

## Step 2 — Record the Current State

Note what exists before migration so you can verify it survived:

```bash
vcluster connect vc-a

echo "--- deployments ---"
kubectl -n app get deployments

echo "--- CRDs ---"
kubectl get crd simjobs.lab.dev

echo "--- K8s version ---"
kubectl version --short

vcluster disconnect
```

## Step 3 — Change the Distro

`configs/vc-a-k8s.yaml` is identical to `configs/vc-a-k3s.yaml` except for the distro field:

```yaml
# before
controlPlane:
  distro:
    k3s:
      enabled: true

# after
controlPlane:
  distro:
    k8s:
      enabled: true
      image:
        tag: v1.31.9
```

Apply the change:

```bash
vcluster create vc-a \
  --namespace ns-a \
  --upgrade \
  --values configs/vc-a-k8s.yaml
```

## Step 4 — Watch the Migration Logs

The migration happens inside the control-plane pod before it hands off to the new image. Tail the logs to see it:

```bash
kubectl -n ns-a logs vc-a-0 -c syncer -f 2>/dev/null | grep -i "migrat"
```

Expected log lines:

```
INFO  Migrating K3s distro certificates to K8s...
INFO  Migration completed successfully
```

Press Ctrl-C once you see the completion message.

## Step 5 — Verify the Image Changed

```bash
kubectl -n ns-a get pod vc-a-0 \
  -o jsonpath='{.spec.containers[*].image}' | tr ' ' '\n' | grep loft
```

Expected: `ghcr.io/loft-sh/kubernetes:v1.31.9`

Before migration this showed the k3s image. Now it shows the upstream Kubernetes image.

## Step 6 — Verify Workloads and CRDs Survived

```bash
vcluster connect vc-a

echo "--- version ---"
kubectl version --short
# Expected: v1.31.9  (no +k3s1 suffix)

echo "--- deployments ---"
kubectl -n app get deployments
# Expected: workload-a 2/2 Running

echo "--- CRD ---"
kubectl get crd simjobs.lab.dev
# Expected: simjobs.lab.dev <timestamp>

vcluster disconnect
```

## Step 7 — Verify the Migration Annotation

The syncer writes an annotation on the StatefulSet to prevent accidental re-migration:

```bash
kubectl -n ns-a get statefulset vc-a \
  -o jsonpath='{.metadata.annotations}' \
  | python3 -m json.tool | grep migrat
```

Expected:

```
"vcluster.loft.sh/distro-migration": "k3s-to-k8s"
```

---

Previous: [Kubernetes Version Upgrade](07-kubernetes-version-upgrade.md) | Next: [Backup and Restore](09-backup-and-restore.md)
