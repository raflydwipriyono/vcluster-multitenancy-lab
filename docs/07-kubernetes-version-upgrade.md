# Kubernetes Version Upgrade

This lab upgrades the Kubernetes version inside vc-b from v1.31 to v1.32, while vc-a remains on its own version. The two tenants run different Kubernetes versions on the same host cluster.

The upgrade path: snapshot first → upgrade CLI if needed → update `image.tag` in the config → apply with `--upgrade`.

> Upgrade one minor version at a time. 1.31 → 1.32 is valid. 1.31 → 1.33 is not.

## Step 1 — Snapshot Before Upgrading

Always snapshot before making any change to a virtual cluster:

```bash
vcluster snapshot create vc-b \
  "container:///data/pre-upgrade-b.tar.gz" \
  --namespace ns-b
```

Poll until complete:

```bash
until vcluster snapshot get vc-b \
  "container:///data/pre-upgrade-b.tar.gz" \
  --namespace ns-b | grep -q "Completed"; do
  echo "waiting..."; sleep 5
done
echo "snapshot ready"
```

## Step 2 — Upgrade the CLI

The CLI version must be greater than or equal to the chart version you are targeting. Upgrade it first:

```bash
vcluster upgrade --version 0.34.0
```

If the CLI is already at this version or higher, the command is a no-op.

## Step 3 — Apply the New Kubernetes Version

`configs/vc-b-upgraded.yaml` sets `image.tag: v1.32.3`. Apply the upgrade:

```bash
vcluster create vc-b \
  --namespace ns-b \
  --upgrade \
  --values configs/vc-b-upgraded.yaml
```

## Step 4 — Watch the Rollout

The control-plane StatefulSet pod restarts with the new image:

```bash
kubectl -n ns-b get pods -w
```

Expected sequence:

```
vc-b-0   2/2   Running      0   <- old pod
vc-b-0   0/2   Terminating  0   <- rolling update
vc-b-0   0/2   Pending      0
vc-b-0   2/2   Running      0   <- new pod (v1.32.3 image)
```

## Step 5 — Verify

Connect to vc-b and check the version:

```bash
vcluster connect vc-b --namespace ns-b
kubectl version --short
```

Expected:

```
Server Version: v1.32.3
```

Verify workloads survived. The synced pods stay running while the control plane restarts. The syncer reconciles them automatically once the control plane is back:

```bash
kubectl -n app get pods
```

Expected: both pods in `Running` state.

```bash
vcluster disconnect
```

## Step 6 — Prove Version Independence

vc-a was not touched. Its version is unchanged:

```bash
vcluster connect vc-a
kubectl version --short
```

Expected:

```
Server Version: v1.31.x+k3s1
```

```bash
vcluster disconnect
```

Two tenants, two different Kubernetes versions, one host cluster.

---

Previous: [Network Policy](06-network-policy.md) | Next: [Distro Migration — K3s to K8s](08-distro-migration.md)
