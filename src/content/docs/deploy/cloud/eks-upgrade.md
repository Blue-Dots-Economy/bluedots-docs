---
title: Upgrade an EKS cluster
description: Move a Blue Dots instance on AWS to a newer Kubernetes version, one minor version at a time.
sidebar:
  order: 3
---

This page is for Blue Dots instances provisioned with `deploy/provision_infra.sh` in [bluedots-automation](https://github.com/Blue-Dots-Economy/bluedots-automation). The path from 1.35 to 1.37 was run on a Blue Dots test instance with two nodes, one in each zone, and the database inside the cluster.

An instance that still keeps its infrastructure settings in `global-values.yaml` must move to `infra.yaml` first.

## What gets upgraded

| Part | How it is upgraded |
|---|---|
| Control plane | `cluster.version` in your instance's `infra.yaml` |
| Nodes (one managed node group) | Follows `cluster.version` |
| `vpc-cni`, `coredns`, `kube-proxy`, EBS CSI driver | Follow `cluster.version` |
| Cluster Autoscaler, if you switched it on | Image tag in the `common-services` chart |

The Blue Dots services themselves need no change.

## What to expect

- Upgrade one version at a time: 1.35 → 1.36 → 1.37.
- With two nodes, each step took about 20 minutes, not counting your own checks.
- With the database inside the cluster, PostgreSQL and Redis stop while they move to a new node. The apps are down for a few minutes, so book a maintenance window.
- `aggregator-api` and `signals-api` may crash and restart until PostgreSQL is back.
- A single-node instance has not been tested.

## 1. Connect to the instance

Get the latest code first. An apply from older code can try to remove the add-ons.

```bash
cd bluedots-automation && git pull
cd deploy
export INSTANCE_DIR=<your-instance-folder>

# <name> and <environment> come from infra.yaml
export CLUSTER=<name>-<environment>-cluster
aws eks update-kubeconfig --name "$CLUSTER" --region <region>
```

Check that `cluster.version` in `infra.yaml` matches the running cluster:

```bash
aws eks describe-cluster --name "$CLUSTER" --query 'cluster.version' --output text
```

## 2. Bring the add-ons under OpenTofu (first time only)

Do this once, before changing the version.

First look for settings someone changed by hand on `aws-node`, `coredns` or `kube-proxy` in `kube-system`. This step can overwrite them.

```bash
bash provision_infra.sh aws eks plan
```

Expect **3 to add** (the three add-ons) and **0 to destroy**. If the plan also changes the node group version, your nodes are behind the control plane and will be replaced. Then run:

```bash
bash provision_infra.sh aws eks apply
```

## 3. Back up the database

PostgreSQL moves to a new node during the upgrade, so take a backup first. For PostgreSQL inside the cluster:

```bash
kubectl -n common-services exec common-services-postgresql-0 -c postgresql -- \
  bash -c 'PGPASSWORD="${POSTGRES_POSTGRES_PASSWORD:-$(cat $POSTGRES_POSTGRES_PASSWORD_FILE)}" pg_dumpall -U postgres' \
  > postgres-before-upgrade.sql
tail -5 postgres-before-upgrade.sql
```

The last lines should say `PostgreSQL database cluster dump complete`. The file holds your data and password hashes, so store it safely. On RDS, take a snapshot instead.

## 4. Upgrade one version

Set the next version in `$INSTANCE_DIR/infra.yaml`:

```yaml
cluster:
  version: "1.36"
```

```bash
bash provision_infra.sh aws eks plan
```

Expect changes **in place** to the cluster, the node group and some add-ons. The OIDC provider may also show as changed. Stop if the plan replaces or destroys anything.

```bash
bash provision_infra.sh aws eks apply
```

The control plane goes first, then new nodes replace the old ones, then the add-ons update. You can watch the nodes from another terminal:

```bash
kubectl get nodes -L topology.kubernetes.io/zone -w
```

**Cluster Autoscaler.** Skip this if it is off. The chart default matches 1.37. While your cluster is on an older version, add this to `common-services-overrides.yaml`, and remove it at 1.37:

```yaml
clusterAutoscaler:
  image:
    tag: v1.36.2   # same minor as cluster.version
```

Then run `bash deploy_services.sh deploy_common_services`.

## 5. Verify

```bash
kubectl get nodes
kubectl get pods -A | grep -vE "Running|Completed"
for a in vpc-cni coredns kube-proxy aws-ebs-csi-driver; do
  aws eks describe-addon --cluster-name "$CLUSTER" --addon-name $a \
    --query 'addon.[addonName,addonVersion,status]' --output text
done
```

All nodes should show the new version and `Ready`, and all four add-ons `ACTIVE`. Sign in to the Signals and Aggregator portals and run the main flows. Then repeat steps 3 to 5 for the next version.

Warnings named "rollback compatibility" for the older version may show `ERROR`. They are about going back, and do not block the next step.

## Roll back a version

:::caution
We have not tested rollback on a Blue Dots instance. Read the [AWS rollback steps](https://docs.aws.amazon.com/eks/latest/userguide/rollback-cluster.html) before you start.
:::

AWS allows it only within these limits:

- You have **7 days** from the end of the upgrade.
- You can go back **one version**, and only until you upgrade again. Be sure 1.36 works well before you move to 1.37.
- **Nodes go back first**, then the control plane.

Do not lower `cluster.version` and apply. OpenTofu does not do the steps in this order. Use the AWS CLI, then set `cluster.version` to match.

1. Check what would block the rollback:

   ```bash
   aws eks list-insights --cluster-name "$CLUSTER" --filter '{"categories": ["ROLLBACK_READINESS"]}'
   ```

2. Add-ons are not rolled back for you. If an insight names one, move it to an older version with `aws eks update-addon` first.
3. Roll back the nodes. The database stops again while it moves, so take a new backup first.

   ```bash
   aws eks list-nodegroups --cluster-name "$CLUSTER"
   aws eks update-nodegroup-version --cluster-name "$CLUSTER" --nodegroup-name <node-group> --kubernetes-version <old-version>
   ```

4. When the nodes are done, roll back the control plane:

   ```bash
   aws eks update-cluster-version --name "$CLUSTER" --kubernetes-version <old-version>
   ```

5. Set `cluster.version` in `infra.yaml` to the old version and run `bash provision_infra.sh aws eks plan`. Stop if it replaces or destroys anything.

## If something goes wrong

| What you see | What to do |
|---|---|
| Pod `Pending` with a volume node affinity conflict | Add a node in the volume's zone |
| Node update stuck on eviction | Find the blocking PodDisruptionBudget, then apply again |
| Apps still crash-looping after a few minutes | Check the PostgreSQL pod in `common-services` first |
| Add-on update failed | Read `aws eks describe-addon` for the cause before applying again |
| Plan wants to destroy an add-on | Do not apply. Get the latest code |
