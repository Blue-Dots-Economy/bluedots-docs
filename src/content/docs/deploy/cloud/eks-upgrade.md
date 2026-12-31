---
title: Upgrade an EKS cluster
description: Move a Blue Dots EKS cluster to a newer Kubernetes version, one minor version at a time.
sidebar:
  order: 3
---

This page is for instances provisioned with `deploy/provision_infra.sh` in [bluedots-automation](https://github.com/Blue-Dots-Economy/bluedots-automation).

Upgrade one minor version at a time (1.35 → 1.36 → 1.37). Treat it as one-way. Run the commands from `deploy/` with `INSTANCE_DIR` exported.

## What to expect

- Each version step takes about 20 to 30 minutes, not counting backups and checks.
- Nodes are replaced one by one. With the database running in the cluster, the apps are down for a few minutes while it moves to a new node. The APIs may crash and restart until it is back.
- Going from 1.35 to 1.37 means two such outages.
- These figures come from a two-node test cluster with one node in each zone. A single-node cluster has not been tested.

## Before each step

1. Review AWS upgrade insights: `aws eks list-insights --cluster-name <cluster>`.
2. Check the nodes run containerd 2.x: `kubectl get nodes -o wide`.
3. Check for `externalIPs` (deprecated). No output means none:
   `kubectl get svc -A -o json | jq -r '.items[]|select(.spec.externalIPs)|.metadata.name'`
4. Check there is a node in every zone that holds a volume:
   `kubectl get nodes -L topology.kubernetes.io/zone` and `kubectl describe pv`.
5. Check no PodDisruptionBudget blocks a drain: `kubectl get pdb -A`.
6. Look for hand-made changes to `aws-node`, `coredns` and `kube-proxy` in `kube-system`. Adopting them as add-ons can overwrite these.
7. Back up the databases and agree a maintenance window.

## Upgrade

1. Set `cluster.version` in `infra.yaml` to the next minor. Remove or update `aws.ebs_csi_addon_version` if set.
2. `bash provision_infra.sh aws eks plan`. Expect in-place updates to the cluster, node group and add-ons. Stop if anything is replaced.
3. `bash provision_infra.sh aws eks apply`. The control plane upgrades first, then the nodes, then the add-ons.
4. Where the Cluster Autoscaler is on, run `bash deploy_services.sh deploy_common_services`. The chart default matches 1.37. While a cluster is on an older minor, set `clusterAutoscaler.image.tag` in `common-services-overrides.yaml` to that minor (for example `v1.36.2`), and remove it once the cluster reaches 1.37.

## After

Insights named for an older version and marked "rollback compatibility" may show `ERROR` after an upgrade. They check whether you could roll back, and do not block the next upgrade.

- `kubectl get nodes` shows the new version and every node `Ready`.
- `kubectl get pods -A` shows nothing `Pending` or crash-looping.
- `aws eks list-addons --cluster-name <cluster>` lists all four add-ons as expected.
- Sign in and run the main user flows.

## If a step fails

- Node update stuck on eviction: find the blocking PodDisruptionBudget, fix it and apply again.
- Pod `Pending` with a volume zone conflict: add a node in the volume's zone.
- Add-on update failed: read `aws eks describe-addon` for the cause before applying again.
