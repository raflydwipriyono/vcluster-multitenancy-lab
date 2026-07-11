# Backup and Restore

A complete backup of a virtual cluster requires two tools:

| Tool | What it covers |
|---|---|
| `vcluster snapshot` | etcd/SQLite data: all K8s objects (Deployments, Services, CRDs, RBAC, PVC specs) |
| Velero + Restic | PersistentVolume data: the actual bytes written to disk |

`vcluster snapshot` restores the PVC object but not the data inside it. Velero fills that gap with file-system-level backup of the volume contents.

## Step 1 — Add a Stateful Workload to vc-a

This gives us PV data worth backing up and restoring.

```bash
vcluster connect vc-a -- bash
kubectl apply -n app -f manifests/stateful-app.yaml
```

Wait for the pod to start writing data:

```bash
sleep 20
POD=$(kubectl -n app get pod -l app=stateful \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n app exec "$POD" -- tail -5 /data/log.txt
```

Expected: timestamped lines written to the volume.

```bash
vcluster disconnect
exit
```

## Step 2 — Snapshot K8s State with vcluster snapshot

```bash
vcluster snapshot create vc-a \
  "container:///data/backup-a.tar.gz" \
  --namespace ns-a

until vcluster snapshot get vc-a \
  "container:///data/backup-a.tar.gz" \
  --namespace ns-a | grep -q "Completed"; do
  echo "waiting..."; sleep 5
done
echo "snapshot complete"
```

Verify the archive exists inside the control-plane pod:

```bash
kubectl -n ns-a exec -it vc-a-0 -- ls -lah /data
```

## Step 3 — Install MinIO (Velero Backend)

Velero needs object storage. This deploys MinIO locally on the host cluster:

```bash
kubectl apply -f manifests/velero-minio.yaml
kubectl -n velero-storage get all
```
wait until the minio pod running before continues.

Install minio client & Create the backup bucket:

```bash
curl -L -o mc https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
./mc --version
sudo mv mc /usr/local/bin/

mc alias set local http://192.168.101.15:30900 velero velero123
mc mb local/velero-backups
```

## Step 4 — Install Velero

```bash
VELERO_VERSION=v1.14.0

curl -L --retry 5 --retry-delay 2 \
  -o velero.tar.gz \
  "https://github.com/vmware-tanzu/velero/releases/download/${VELERO_VERSION}/velero-${VELERO_VERSION}-linux-amd64.tar.gz"
tar -xzf velero.tar.gz

sudo mv "velero-${VELERO_VERSION}-linux-amd64/velero" /usr/local/bin/velero
velero version --client-only
```

Write the MinIO credentials:

```bash
cat > /tmp/credentials-velero <<'EOF'
[default]
aws_access_key_id=velero
aws_secret_access_key=velero123
EOF
```

Install Velero on the host cluster with file-system backup (Restic) enabled:

```bash
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.10.0 \
  --bucket velero-backups \
  --secret-file /tmp/credentials-velero \
  --use-volume-snapshots=false \
  --use-node-agent \
  --default-volumes-to-fs-backup \
  --backup-location-config \
    "region=minio,s3ForcePathStyle=true,s3Url=http://minio.velero-storage.svc.cluster.local:9000"

kubectl -n velero get pods
```

Both the `velero` controller and the `node-agent` DaemonSet pod must be `Running` before continuing.

## Step 5 — Back Up PV Data with Velero

The vCluster syncer copies PVC objects from inside vc-a into `ns-a` on the host. Backing up `ns-a` at the host level captures all PV data for tenant A.

Find the synced pod that has the data volume mounted:

```bash
SYNCED_POD=$(kubectl -n ns-a get pods -l app=stateful \
  --no-headers | awk '{print $1}' | head -1)

echo "Annotating: $SYNCED_POD"
```

Opt this pod's volume into file-system backup:

```bash
kubectl -n ns-a annotate pod "$SYNCED_POD" \
  backup.velero.io/backup-volumes=data
```

Create the Velero backup:

```bash
velero backup create backup-ns-a \
  --include-namespaces ns-a \
  --default-volumes-to-fs-backup \
  --wait

velero backup describe backup-ns-a --details
```

Verify the backup landed in MinIO:

```bash
mc ls local/velero-backups/
mc ls local/velero-backups/backups/
mc ls local/velero-backups/backups/backup-ns-a/
```

## Step 6 — Simulate Disaster

Delete the entire virtual cluster including the namespace:

```bash
vcluster delete vc-a \
  --namespace ns-a \
  --delete-namespace
```

Verify it is gone:

```bash
kubectl get namespace ns-a 2>/dev/null || echo "ns-a deleted"
vcluster list | grep vc-a || echo "vc-a deleted"
```

## Step 7 — Restore: Velero First, then vcluster restore

The restore order matters. `vcluster restore` reads the snapshot from a `container://` path inside a PVC in `ns-a`. That PVC does not exist until Velero restores the namespace.

**Restore the namespace and PV data with Velero:**

```bash
velero restore create restore-ns-a \
  --from-backup backup-ns-a \
  --wait

velero restore describe restore-ns-a
```

Expected: `Phase: Completed`

Verify the namespace and PVC are back:

```bash
kubectl get namespace ns-a
kubectl -n ns-a get pvc
```

**Restore the K8s state from the vCluster snapshot:**

```bash
vcluster restore vc-a \
  "container:///data/backup-a.tar.gz" \
  --namespace ns-a
```

Watch the control plane come back:

```bash
kubectl -n ns-a get pods -w
```

**Reapply the vcluster.yaml configuration:**

This is a current limitation — the config is included in the snapshot but not automatically re-applied on restore. Run one more upgrade command to close the loop:

```bash
vcluster create vc-a \
  --namespace ns-a \
  --upgrade \
  --values configs/vc-a-k8s.yaml

ctrl + C
vcluster disconnect
```

## Step 8 — Verify the Restore

```bash
vcluster connect vc-a -- bash
```

Check deployments:

```bash
kubectl -n app get pods -o wide
```

Expected: `workload-a` and `stateful-app` both in `Running` state.

Check the CRD:

```bash
kubectl get crd simjobs.lab.dev
```

Expected: present.

Check the PV data:

```bash
POD=$(kubectl -n app get pod -l app=stateful \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n app exec "$POD" -- tail -5 /data/log.txt

date

POD=$(kubectl -n app get pod -l app=stateful \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n app exec "$POD" -- head -5 /data/log.txt
```

Expected: log entries from before the disaster are present. The Velero restore brought back the bytes on disk; the vCluster snapshot brought back the K8s objects.

```bash
vcluster disconnect
exit
```

---

Previous: [Distro Migration — K3s to K8s](08-distro-migration.md) | Next: [vCluster Platform](10-platform.md)
