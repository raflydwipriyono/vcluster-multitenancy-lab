# Network Policy

## Default Behavior

Kubernetes applies no network isolation between namespaces by default. Without a NetworkPolicy, any pod in `ns-a` can reach any pod in `ns-b` by IP address. They are on the same network fabric and there is nothing blocking them.

This lab verifies open traffic before applying a policy, then verifies the block after.

> k3s ships Flannel, which supports basic NetworkPolicy. This is sufficient for the lab. For full policy semantics in production, consider replacing Flannel with Calico.

## Step 1 — Get a Target IP

Find the IP of a synced workload-a pod on the host:

```bash
NSA_POD=$(kubectl get pods -n ns-a \
  --no-headers | grep -v "^vc-a-0" | awk '{print $1}' | head -1)

NSA_POD_IP=$(kubectl get pod -n ns-a "$NSA_POD" \
  -o jsonpath='{.status.podIP}')

echo "Target: $NSA_POD at $NSA_POD_IP"
```

## Step 2 — Verify Open Traffic (Before Policy)

Deploy a probe pod in `ns-b` on the host:

```bash
kubectl run -n ns-b net-probe \
  --image=curlimages/curl:latest \
  --restart=Never \
  -- sleep 3600

kubectl wait -n ns-b pod/net-probe \
  --for=condition=Ready \
  --timeout=60s
```

Attempt a cross-tenant request:

```bash
kubectl exec -n ns-b net-probe -- \
  curl -s --max-time 5 "http://${NSA_POD_IP}:80" | head -3
```

Expected: nginx welcome HTML. The request succeeded — tenant B's pod can reach tenant A's pod with no restriction.

## Step 3 — Apply the Deny Policy

```bash
kubectl apply -f manifests/netpol.yaml
```

The policy in `manifests/netpol.yaml` allows ingress into each tenant namespace only from pods within that same namespace. Traffic from any other namespace, including other tenant namespaces, is denied.

Wait for the policy to propagate:

```bash
sleep 5
```

## Step 4 — Verify the Block (After Policy)

Retry the same cross-tenant request:

```bash
kubectl exec -n ns-b net-probe -- \
  curl -s --max-time 5 "http://${NSA_POD_IP}:80"

echo "Exit code: $?"
```

Expected: the command times out and exits with a non-zero code (typically `28` for curl timeout). The request no longer reaches tenant A.

## Step 5 — Verify Intra-Tenant Traffic Still Works

Traffic within the same tenant namespace should be unaffected:

```bash
kubectl run -n ns-a self-probe \
  --image=curlimages/curl:latest \
  --restart=Never \
  -- sleep 3600

kubectl wait -n ns-a pod/self-probe \
  --for=condition=Ready \
  --timeout=60s

kubectl exec -n ns-a self-probe -- \
  curl -s --max-time 5 "http://${NSA_POD_IP}:80" | head -3
```

Expected: nginx welcome HTML. Intra-tenant traffic is not affected by the policy.

## Cleanup Probe Pods

```bash
kubectl delete pod -n ns-b net-probe
kubectl delete pod -n ns-a self-probe
```

---

Previous: [Isolation Proof](05-isolation-proof.md) | Next: [Kubernetes Version Upgrade](07-kubernetes-version-upgrade.md)
