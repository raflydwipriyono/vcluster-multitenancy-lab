# Infrastructure

## Install k3s on vm-x

```bash
curl -sfL https://get.k3s.io | sh -
```

Copy the kubeconfig to your home directory and fix permissions:

```bash
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
chmod 600 ~/.kube/config
```

The default kubeconfig points to `127.0.0.1`. Replace it with the LAN IP so the config works from other machines later:

```bash
sed -i 's/127.0.0.1/192.168.101.15/' ~/.kube/config
```

Verify the node is ready:

```bash
kubectl get nodes
```

Expected output:

```
NAME   STATUS   ROLES                  AGE   VERSION
vm-x   Ready    control-plane,master   1m    v1.31.x+k3s1
```

## Install kubectl

k3s ships its own `kubectl` symlinked at `/usr/local/bin/kubectl`. No separate install is needed.

## Install the vCluster CLI

Pin to a specific version for reproducibility:

```bash
VCLUSTER_VERSION="0.32.2"
curl -L -o vcluster \
  "https://github.com/loft-sh/vcluster/releases/download/v${VCLUSTER_VERSION}/vcluster-linux-amd64"
sudo install -m 0755 vcluster /usr/local/bin/vcluster
```

Verify:

```bash
vcluster --version
```

Expected output:

```
vCluster version 0.34.0
```

> The CLI version must always be greater than or equal to the chart version of any vCluster instance you manage. When you need to upgrade running instances in [Lab 7](07-kubernetes-version-upgrade.md), you upgrade the CLI first with `vcluster upgrade --version <NEW_VERSION>`.

## Install Helm

Helm is required for [Lab 4 — Tenant B](04-tenant-b.md) which creates a virtual cluster using `helm install` directly:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

```bash
helm version
```

---

Previous: [Prerequisites](01-prerequisites.md) | Next: [Tenant A — CLI Creation](03-tenant-a.md)
