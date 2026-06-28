# vCluster Platform

vCluster Platform is a management control plane that sits on top of one or more host clusters. It provides a web UI for creating and managing virtual clusters, RBAC for scoping team access to individual virtual clusters, templates for standardising approved configurations, and AutoSnapshots for scheduled backup.

This lab installs the Platform on vm-x, creates tenant C via the Platform UI, and creates a template.

## Step 1 — Install the Platform

The Platform is installed onto the current cluster using the vCluster CLI:

```bash
vcluster platform start
```

This deploys into the `vcluster-platform` namespace. The installation takes about 60 seconds.

Verify the pods are running:

```bash
kubectl -n vcluster-platform get pods
```

Expected:

```
NAME                  READY   STATUS    AGE
loft-xxx              1/1     Running   1m
loft-agent-xxx        1/1     Running   1m
```

## Step 2 — Authenticate the CLI

```bash
vcluster platform login
```

## Step 3 — Access the UI

From your workstation, open an SSH tunnel:

```bash
ssh -L 8080:localhost:8080 ubuntu@192.168.101.15 -N &
```

Open `http://localhost:8080` in your browser. Complete the first-run wizard to set an admin username and password.

Alternatively, expose the Platform as a NodePort for LAN access:

```bash
kubectl -n vcluster-platform patch svc loft \
  --type='merge' \
  -p '{"spec":{"type":"NodePort","ports":[{"port":443,"nodePort":30443}]}}'
```

Then access `https://192.168.101.15:30443` from any device on your LAN.

## Step 4 — Create a Project

Projects group virtual clusters and control which teams can access them.

**In the browser:** Projects → Create → Name: `proj-lab` → Save

**Or via CLI:**

```bash
vcluster platform create project proj-lab
```

## Step 5 — Create Tenant C via the Platform UI

**In the browser:** Virtual Clusters → + Create → Name: `vc-c` → Project: `proj-lab` → paste the contents of `configs/vc-c.yaml` into the values field → Create

**Or via CLI:**

```bash
vcluster platform create vcluster vc-c \
  --project proj-lab \
  --values configs/vc-c.yaml
```

List Platform-managed virtual clusters:

```bash
vcluster platform list vclusters --project proj-lab
```

Expected:

```
NAME   CLUSTER   STATUS   AGE
vc-c   vm-x      Running  30s
```

## Step 6 — Create a Template

Templates let you define approved configurations that team members can select when creating virtual clusters through the Platform UI:

```bash
kubectl apply -f manifests/vcluster-template.yaml
```

The template appears in the Platform UI under Templates and becomes selectable during virtual cluster creation.

---

Previous: [Backup and Restore](09-backup-and-restore.md) | Next: [Multi-Cluster](11-multi-cluster.md)
