# Multi-Cluster

This lab connects vm-y as a second managed host cluster. Tenant C (vc-c) is then moved to run on vm-y, but remains accessible from the Platform on vm-x.

## Step 1 — Install k3s on vm-y

Run this on **vm-y**:

```bash
curl -sfL https://get.k3s.io | sh -
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
chmod 600 ~/.kube/config
sed -i 's/127.0.0.1/192.168.101.16/' ~/.kube/config
kubectl get nodes
```

Expected:

```
NAME   STATUS   ROLES                  AGE   VERSION
vm-y   Ready    control-plane,master   1m    v1.31.x+k3s1
```

## Step 2 — Merge Kubeconfigs on vm-x

Run this on **vm-x**:

```bash
scp ubuntu@192.168.101.16:~/.kube/config ~/.kube/config-vm-y
```

Merge the two configs:

```bash
KUBECONFIG=~/.kube/config:~/.kube/config-vm-y \
  kubectl config view --flatten > ~/.kube/config-merged

mv ~/.kube/config-merged ~/.kube/config
```

Rename the contexts so they are easy to identify. The k3s default context name is `default`. After merging there will be a conflict — rename each:

```bash
kubectl config get-contexts
```

Use the output to identify which context belongs to vm-x and which to vm-y, then rename:

```bash
kubectl config rename-context default vm-x
# If vm-y also has a context named "default":
kubectl config rename-context default vm-y
```

Verify:

```bash
kubectl config get-contexts
```

Expected:

```
CURRENT   NAME   CLUSTER
*         vm-x   vm-x
          vm-y   vm-y
```

## Step 3 — Connect vm-y to the Platform

Make sure you are on the vm-x context and logged into the Platform:

```bash
kubectl config use-context vm-x
vcluster platform login
```

Connect vm-y. This installs the Platform Agent Helm chart onto vm-y. The agent makes an outbound HTTPS connection back to the Platform on vm-x. No inbound connection from vm-x to vm-y is required:

```bash
vcluster platform add cluster vm-y \
  --display-name "VM Y" \
  --context vm-y
```

Wait about 60 seconds for the agent to install and register.

Verify the agent is running on vm-y:

```bash
kubectl --context vm-y -n vcluster-platform get pods
```

Expected: `loft-agent-xxx   1/1   Running`

Verify vm-y appears in the Platform:

```bash
vcluster platform list clusters
```

Expected:

```
CLUSTER   AGE
vm-x      1h
vm-y      30s
```

## Step 4 — Move Tenant C to vm-y

Delete vc-c from vm-x:

```bash
vcluster platform delete vcluster vc-c --project proj-lab
```

Re-create it targeting vm-y:

```bash
vcluster platform create vcluster vc-c \
  --project proj-lab \
  --cluster vm-y \
  --values configs/vc-c.yaml
```

Verify the namespace appeared on vm-y:

```bash
kubectl --context vm-y get namespace ns-c
kubectl --context vm-y -n ns-c get pods
```

Expected: `vc-c-0   2/2   Running` — control plane running on vm-y.

Verify the Platform on vm-x still lists and manages it:

```bash
kubectl config use-context vm-x
vcluster platform list vclusters --project proj-lab
```

Expected:

```
NAME   CLUSTER   STATUS   AGE
vc-c   vm-y      Running  1m
```

## Step 5 — Connect to vc-c Through the Platform Proxy

The Platform proxy handles routing. You do not need vm-y's kubeconfig file:

```bash
vcluster platform connect vcluster vc-c --project proj-lab
```

```bash
kubectl get nodes
```

Expected: `vm-y   Ready` — the vm-y node, accessed from vm-x via the Platform proxy.

Deploy a workload:

```bash
kubectl create namespace app
kubectl -n app create deployment workload-c \
  --image=nginx:alpine \
  --replicas=2
kubectl -n app get pods
```

Pods are running on vm-y. You are managing them from vm-x through the Platform.

```bash
vcluster disconnect
```

## Summary

All three tenants are now visible in one place:

```bash
vcluster platform list vclusters --project proj-lab
```

Expected:

```
NAME   CLUSTER   NAMESPACE   STATUS   K8S VER   CREATED VIA   AGE
vc-a   vm-x      ns-a        Running  v1.31.9   CLI           3h
vc-b   vm-x      ns-b        Running  v1.32.3   Helm          3h
vc-c   vm-y      ns-c        Running  v1.32.3   Platform UI   10m
```

---

Previous: [vCluster Platform](10-platform.md) | Next: [Cleanup](12-cleanup.md)
