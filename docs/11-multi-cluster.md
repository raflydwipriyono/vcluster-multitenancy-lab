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

curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Expected:

```
NAME   STATUS   ROLES                  AGE   VERSION
vm-y   Ready    control-plane,master   1m    v1.31.x+k3s1
```

## Step 2 — Install vCluster CLI on vm-y

```
curl -L -o vcluster "https://github.com/loft-sh/vcluster/releases/latest/download/vcluster-linux-amd64" && sudo install -c -m 0755 vcluster /usr/local/bin && rm -f vcluster
```


## Step 3 - Connect k3s cluster on vm-y from vCluster Platform UI

To connect vm-y to Platform, we decide to make a new access key for the authentication (separated access key used in vm-x).
Make sure the new access key all option in scope are uncheck and limit scope are empty (to make this access key unrestricted)

In the browser : In left bar menu find SSH Keys → Access Keys → Create access key → uncheck all option → create access key
Then access key CRD should look like this

```
apiVersion: management.loft.sh/v1
kind: OwnedAccessKey
metadata:
  name: ''
spec:
  user: admin
  displayName: vcluster-server-2
```

Then proceed to connect vm-y to platform

In the browser : In left bar menu find Control Plane Cluster → Host Cluster → Connect Cluster → Select vCluster CLI → Enter the cluster name and Next → Copy the command Paste the command in the vm-y terminal

Exec this command in vm-y and it will install vcluster platform agent on vm-y

```
vcluster platform logout
cp /etc/rancher/k3s/k3s.yaml ~/.kube/k3s.yaml
KUBECONFIG=/root/.kube/k3s.yaml vcluster platform login https://192.168.101.15:32636 --access-key <inser-your-access-key-here> --insecure
KUBECONFIG=/root/.kube/k3s.yaml vcluster platform add cluster vcluster-server-2 --display-name "vcluster-server-2" --helm-values 'https://192.168.101.15:32636/clusters/agent-values/vcluster-server-2?token=REDACTED' 
```

## Step 4 — Create new tenant in vm-y

In the browser : In left bar menu select project (ex. Default project) → find Tenant Clusters → Create Tenant Cluster → Select template → select vcluster-server-2 as the control plane host → Create cluster

Notes: If vm-y is not shown in the control plane host options, please log out and login again in the platfrom ui.

Verify the namespace appeared on vm-y:

```bash
kubectl get ns 
kubectl get all -n loft-default-v-tenant-d
```

Expected: `pod/tenant-d-0  1/1   Running` — control plane running on vm-y.

Verify the Platform lists and manages it:

```bash
vcluster list --driver platform
```

Expected:

```
NAME   |        NAMESPACE        | PROJECT | STATUS | VERSION
tenant-d | loft-default-v-tenant-d | default | Ready  | 0.35.0 
```

## Step 5 — Connect to tenant-d Through the Platform Proxy

The Platform proxy handles routing. You do not need vm-y's kubeconfig file:
exec from vm-y

```bash
vcluster disconnect
vcluster platform logout
vcluster platform login https://192.168.101.15:32636 --access-key <insert-your-acces-key> --insecure
```

Get vcluster tenant-d kubeconfig from platfrom:
In the browser : In left bar menu find Tenant Clusters → Select tenant-d → Click Connect button → select Generate Kubeconfig with vcluster Platform authentication → Copy or Download the kubeconfig file

use the new kubeconfig file in vm-y to connect to tenant-d
```
nano /root/tenant-d-kubeconfig.yaml 
unset KUBECONFIG
export KUBECONFIG=/root/tenant-d-kubeconfig.yaml 
kubectl config current-context   #expectation output : vcluster-platform-vcluster_tenant-d_default
```

Deploy a workload:

```bash
kubectl create namespace app
kubectl -n app create deployment workload-d \
  --image=nginx:alpine \
  --replicas=2
kubectl -n app get pods
```

Verify workload visible from platform UI

In the browser : In left bar menu find Tenant Clusters → Select tenant-d → Inspect Resources → check Namespace and Pods tab 

---

Previous: [vCluster Platform](10-platform.md) | Next: [Cleanup](12-cleanup.md)
