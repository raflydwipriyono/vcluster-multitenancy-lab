# Prerequisites

## Hardware

| Machine | Role | CPU | RAM | Disk |
|---|---|---|---|---|
| vm-x | Primary host cluster, Platform | 3 vCPU | 6 GB | 40 GB |
| vm-y | Secondary host cluster | 2 vCPU | 4 GB | 40 GB |

vm-y is only needed for [Lab 11 — Multi-Cluster](11-multi-cluster.md). You can complete Labs 1–10 with vm-x alone.

## Operating System

Ubuntu 22.04 LTS on both machines.

## Network

- Both machines reachable from each other over LAN
- vm-x IP: `192.168.10.10`
- vm-y IP: `192.168.10.20`
- Outbound internet access on both machines for pulling images and Helm charts

If your IPs differ, replace `192.168.10.10` and `192.168.10.20` in every command throughout this lab.

## Tools installed on vm-x

The following will be installed during the lab:

- `kubectl`
- `k3s`
- `vcluster` CLI
- `helm`
- `velero` CLI
- `mc` (MinIO client)

## Tools installed on your workstation (optional)

A browser to access the vCluster Platform UI. You will set up an SSH tunnel to reach it.

---

Next: [Infrastructure](02-infrastructure.md)
