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

## Step 2 — Authenticate the CLI & reset your admin password

```bash
vcluster platform login
vcluster platform reset password --user=admin
```

## Step 2 — Reset your admin password & Access the UI

expose the Platform as a NodePort for LAN access:

```bash
vcluster platform reset password --user=admin

kubectl patch svc loft \
  -n vcluster-platform \
  --type=merge \
  -p '{"spec":{"type":"NodePort"}}'

kubectl get svc loft -n vcluster-platform
```

Then access `https://192.168.101.15:<nodeport>` from any device on your LAN.

Activate your vcluster platfrom by entering email address. or use disposable temporary email.
Save the vcluster platform instace ID if you use the vcluster for production.

## Step 3 — Create a Project

Projects group virtual clusters and control which teams can access them. For this example we create a project for>

**In the browser:** Projects → Create → Name: `admin-project` → Save

**Or via CLI:**

```bash
vcluster platform create project admin-project
```


## Step 4 - Create Access Key & Authenticate the CLI

Access https://192.168.101.15:<nodeport>/profile/access-keys →  Create Access Key → Check Allow key to be used with the CLI box → In limit scope select the project admin-project → save the access key

```bash
vcluster platform login https://192.168.101.15:<nodeport> --access-key <pastekeyhere> --insecure

vcluster platform connect management
```

## Step 5 — Create a Tenant Template

Templates let you define approved configurations that team members can select when creating virtual clusters through the Platform UI:

**In the browser:** Cluster Templates → Create Template →  Specify the Tenant template as you wish

For this example, we will use the tenant cluster template from vcluster platfrom docs

```bash
kubectl apply -f manifests/vcluster-template.yaml
```

The template appears in the Platform UI under Templates and becomes selectable during virtual cluster creation.


## Step 6 — Create Tenant C via the Platform UI

**In the browser:** Tenant Clusters → Create Tenant Cluster→ Virtual Clusters →  Select the newly created tenant template → Select Control plane host to Local Cluster → Assign role to admin user as Cluster Role → Create Cluster

List Platform-managed virtual clusters:

```bash
vcluster connect vc-c --project admin-project --driver platform
vcluster platform list vclusters --project admin-project
```

Expected:

```
    NAME |         NAMESPACE         |    PROJECT    | STATUS | VERSION | CONNECTED |  AGE   
  -------+---------------------------+---------------+--------+---------+-----------+--------
    vc-c | loft-admin-project-v-vc-c | admin-project | Ready  | 0.35.0  | True      | 8m20s 
```

## Step 7 — Add existing tenant cluster

**In the browser:** Tenant Clusters → Add Existing Cluster →  add existing tenant cluster → insert vc-a and ns-a →  copy the command

```
vcluster disconnect
vcluster platform add vcluster vc-a \
--project=admin-project \
--namespace ns-a 
```

The template appears in the Platform UI under Templates and becomes selectable during virtual cluster creation.

---

Previous: [Backup and Restore](09-backup-and-restore.md) | Next: [Multi-Cluster](11-multi-cluster.md)

