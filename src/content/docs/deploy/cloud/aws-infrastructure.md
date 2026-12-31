---
title: AWS Infrastructure Setup
description: Provision the AWS EKS cluster, database and storage for a Blue Dots deployment with OpenTofu/Terragrunt, and set which domain it runs.
sidebar:
  attrs:
    class: bd-changed
  order: 1
changed_sections:
  - _top
  - 1-get-the-code-and-create-your-instance-folder
  - 2-fill-in-infrayaml-and-global-valuesyaml
  - choose-the-domain
  - 3-generate-secretsyaml
  - 4-authenticate-and-provision
  - managed-postgres-rds-vs-in-cluster
  - cluster-backups-aws-backup
  - 5-connect-and-validate
  - changing-infrastructure-later
  - configuration-reference-sizing-zones-and-access
  - what-goes-in-secretsyaml
---

First of two steps to run Blue Dots in the cloud: standing up the infrastructure. Then [AWS Deployment](/deploy/cloud/aws-deployment/) installs the application charts onto it.

## Prerequisites

| Tool | Minimum | Purpose |
| --- | --- | --- |
| `bash`, `git` | 4.x / 2.x | run the scripts, clone |
| `aws` CLI | 2.x | AWS auth/STS, EKS kubeconfig |
| `tofu` (OpenTofu) | ≥ 1.10 | provision cloud resources; S3 state locking needs 1.10+ |
| `terragrunt` | ≥ 0.90 | wraps tofu; per-module state |
| `kubectl` | ≥ 1.24 | talk to EKS |
| `helm` | ≥ 3.13 | install the charts |
| `yq` | v4 | used by the deploy scripts |
| `jq` | ≥ 1.6 | validates fetched config JSON during deploy |
| `openssl`, `python3`, `curl` | any recent | generate secrets, write `cloud-values.yaml`, fetch app configs |

Also required: **AWS credentials** that can create VPC/EKS/IAM/S3/RDS resources, **DNS control** for the public hostnames you plan to serve, a **GHCR token** (`read:packages`) if any image is private, and **SMTP credentials** for outbound email.

## 1. Get the code and create your instance folder

```bash
git clone https://github.com/Blue-Dots-Economy/bluedots-automation.git
cd bluedots-automation/deploy
```

Every deployment gets its **own folder** under `deploy/`, created by copying the template. Every command in this guide runs from `deploy/`, and the scripts find your folder through `INSTANCE_DIR`:

```bash
cp -r template my-dev-cluster        # a name ending in -cluster is git-ignored
export INSTANCE_DIR=my-dev-cluster
```

The folder name is separate from the `environment` value you set next. The folder can be called anything, while `environment` is the short value (`dev`, `stg`, `prod`) that appears in AWS resource names.

:::note[Instances on the old layout]
An instance set up under `opentofu/aws/` with `install.sh` keeps its infrastructure settings in `global-values.yaml`. It must move to `infra.yaml` before you use these commands.
:::

## 2. Fill in `infra.yaml` and `global-values.yaml`

`infra.yaml` holds the cloud infrastructure. Set these first and do not change them later, because they decide every AWS resource name:

```yaml
name: "acme"             # your organisation or product slug
environment: "prod"      # dev | stg | prod
region: "ap-south-1"
```

Then check the rest of the file: cluster size, database, backup, VPN and bastion. Set `cluster.public_endpoint: true` if you will run `kubectl` from outside the VPC, and add your team's SSH public keys to `bastion.authorized_keys`. Every key is in the [infra.yaml reference](https://github.com/Blue-Dots-Economy/bluedots-automation/blob/main/docs/infra-reference.md).

:::caution
`environment` must be **1–9 lowercase letters or digits**, with no hyphens. `prod` and `dev2` are fine; `production` and `pre-prod` are rejected.
:::

`global-values.yaml` holds the settings the services read: hostnames, email, domain and feature toggles. Edit the block of anchors at the top of the file. Before you provision, set the hosts (`_signals_public_hosts`, `_aggregator_host`, `_grafana_host`) and `_campaign_manager_redirect_uris`, which must not be empty even when Campaign Manager is off.

### Choose the domain

A deployment runs one domain (the code calls a domain a *network*). Three anchors in the top block of `global-values.yaml` set it:

```yaml
_signals_served_domains: &signals_served_domains "blue_dot/provider,blue_dot/seeker"
_network: &network "blue_dot"
_brand:   &brand   ""
```

- `_network` is the domain folder name under `examples/schemas/` in the Signals DPG repository (and under `config/` in the Aggregator). The default `blue_dot` is the jobs domain; `purple_dot` and `orange_dot` are set the same way. The list of domains is on [Domains, Participant Types & Instances](/about/key-concepts/networks-domains-instances/).
- `_signals_served_domains` lists `<network-id>/<domain>` pairs, where each `<domain>` is a participant type. The domain id is the `id` in that folder's `network.json`. It matches the folder name for every domain except the Yellow Dot (education) domain, so read Yellow's id from its `network.json`.
- `_brand` is an optional brand sub-folder of the domain (its own logo and copy). Leave it `""` for none. A brand does not change the domain.

The Signals API, the Signals UI, the consent text and the Aggregator all read these anchors, so set them once here.

## 3. Generate `secrets.yaml`

```bash
bash generate_secrets.sh
```

The script fills every password and key it can generate in `$INSTANCE_DIR/secrets.yaml`, and never replaces a value that is already set. Open the file and replace each `UPDATE_THIS_VALUE` you need. Leave the ones for features you do not use. See [What goes in `secrets.yaml`](#what-goes-in-secretsyaml).

:::caution
`secrets.yaml` holds live passwords. Never commit it, and keep a safe copy.
:::

## 4. Authenticate and provision

Get a live AWS session first:

```bash
aws configure                    # static access keys, or
aws sso login                    # SSO, if your organisation uses it

aws sts get-caller-identity      # must succeed before continuing
```

Then plan and apply:

```bash
bash provision_infra.sh aws plan
bash provision_infra.sh aws apply    # VPC, EKS, IAM, storage, RDS (20-30 minutes)
```

The first run creates the bucket that holds the OpenTofu state. Read the plan and confirm the name, environment, region and account are what you expect. The apply also writes `$INSTANCE_DIR/cloud-values.yaml` (bucket name, database endpoint, IAM role), which the deploy reads.

If you change hostnames or database settings later, refresh that file:

```bash
bash provision_infra.sh aws output-file apply
```

### Managed Postgres (RDS) vs in-cluster

By default the apply creates a managed **RDS PostgreSQL** database and the services use it. To run PostgreSQL inside the cluster instead, set `database.enabled: false` in `infra.yaml` and `postgresql.enabled: true` in `common-services-overrides.yaml`.

### Cluster backups (AWS Backup)

The apply also turns on AWS Backup for the cluster: Kubernetes objects plus every disk the pods use (through the EBS, EFS and S3 CSI drivers), captured together on a schedule. It is on in the template (`backup.enabled: true`) with these settings:

| Setting | Template value |
|---|---|
| `backup.schedule` | daily, `cron(30 18 ? * * *)` (00:00 IST) |
| `backup.retention_days` | 30 |
| `backup.vault_lock` | `true`, bounded by `backup.min_retention_days` (7) and `backup.max_retention_days` (35) |

To apply or re-apply only this part: `bash provision_infra.sh aws backup plan`, then `bash provision_infra.sh aws backup apply`.

:::note
This does not cover the managed RDS database, which keeps its own backups (`database.backup_days`).
:::

**Restoring is always a manual step**, done with the scripts in `infra/aws/scripts/aws-backup/`. The basic flow, from the repository root:

```bash
export INSTANCE_DIR=$PWD/deploy/<instance>   # absolute path
cd infra/aws/scripts/aws-backup

./trigger-backup.sh                  # on-demand backup, if you don't want to wait for the schedule
./list-recovery-points.sh --latest   # find the recovery point to restore

# EBS volumes are locked to one zone, so get the target cluster's zone first
kubectl get nodes -o jsonpath='{.items[0].metadata.labels.topology\.kubernetes\.io/zone}'

./trigger-restore.sh --target-cluster <name> --az <az>   # asks you to type `yes`; refuses to run non-interactively
./restore-status.sh <RestoreJobId> --watch

export KUBECONFIG=/path/to/target-cluster-kubeconfig.yaml
./verify-restore.sh                  # pod and volume health on the cluster KUBECONFIG points at
```

That is enough for a first restore, but read the [AWS Backup operator's guide](https://github.com/Blue-Dots-Economy/bluedots-automation/blob/main/infra/aws/scripts/aws-backup/README.md) before you run one for real. It covers restoring specific namespaces, checking that the data came back, cleaning up after a restore test, and common failures.

## 5. Connect and validate

```bash
bash provision_infra.sh aws grant_admin        # give your own AWS identity admin rights on the cluster
aws eks update-kubeconfig --name <name>-<environment>-cluster --region <region>
bash provision_infra.sh aws default_sc         # make a StorageClass the cluster default

kubectl config current-context                 # the new cluster, not minikube or another account's
kubectl get nodes                              # Ready
kubectl get sc                                 # your default StorageClass
bash deploy_services.sh preflight              # tools, cluster, secrets and cloud-values, all in one
```

With a private cluster endpoint, connect to the VPN or use the bastion before these commands. `default_sc` uses `cluster.storage_class` from `infra.yaml`. It can create only `gp3`, so any other class must already exist.

Infrastructure is up once `preflight` passes. Continue to [AWS Deployment](/deploy/cloud/aws-deployment/) to install the application charts.

## Changing infrastructure later

This class of change touches real AWS resources, so always preview before applying:

```bash
bash provision_infra.sh aws <part> plan      # shows what would change; changes nothing
bash provision_infra.sh aws <part> apply
```

If the plan says **destroy** or **replace** on a database, node group or bucket, stop and get a second pair of eyes.

| Change | Edit in `infra.yaml` | Part |
|---|---|---|
| Who can reach the VPN port | `vpn.ingress_cidrs` | `pritunl` |
| Who can reach SSH and the VPN admin UI | `vpn.admin_ingress_cidrs` | `pritunl` |
| S3 buckets and CORS | `storage.*` | `storage`, then `output-file`, then `bash deploy_services.sh deploy_aggregator` |
| Database size | `aws.database_instance_class`, `database.storage_gb` | `rds` |
| Node count or size | `cluster.nodes_min`, `cluster.nodes_max`, `cluster.node_disk_gb`, `aws.node_instance_type` | `eks` |
| Kubernetes version | `cluster.version` | See [Upgrade an EKS cluster](/deploy/cloud/eks-upgrade/) |
| Cluster backup schedule, retention, on or off | `backup.*` | `backup` |

SSH keys for the bastion and VPN hosts are written only when the host is first created. To add or remove a key later, edit `authorized_keys` on the host.

:::caution
Changing the node instance type or disk size replaces the whole node group, and pods move to new machines. Do it in a maintenance window.

Infrastructure changes have **no** one-command undo, unlike a Helm release. That is why you preview with `plan`.
:::

## Configuration reference: sizing, zones and access

The common sizing and access settings are all in `infra.yaml`. The values below are the ones in the template.

For the monthly cost of these choices, and the database size the cost estimate assumes, see [Cost & Sizing](/about/cost-and-sizing/).

**Compute (EKS nodes)**

| Setting | Key | Template value |
|---|---|---|
| Kubernetes version | `cluster.version` | `1.37` |
| Node instance type | `aws.node_instance_type` | `m6a.xlarge` |
| Node count (min / max) | `cluster.nodes_min` / `cluster.nodes_max` | `2` / `6` |
| Node disk (GB) | `cluster.node_disk_gb` | `40` |
| Capacity type | `aws.node_capacity_type` | `ON_DEMAND` |

**Network and availability zones**

| Setting | Key | Template value |
|---|---|---|
| VPC address range | `network.cidr` | `10.0.0.0/16` (must be `/16` to `/22`) |
| Subnets and their AZ | `network.subnet_config` (each entry sets `availability_zone`) | 6 subnets across 2 AZs |
| Outbound internet for private subnets | `network.nat_gateway` | `true` |

**VPN and bastion (private cluster access)**

| Setting | Key | Template value |
|---|---|---|
| Enable or disable each | `vpn.enabled`, `bastion.enabled` | both `true` |
| VPN instance size | `aws.vpn_instance_type` | `t3.small` |
| Bastion SSH keys | `bastion.authorized_keys` | placeholders, one line per developer |
| Bastion instance size | `aws.bastion_instance_type` | `t3.medium` |

The VPN port is open by design (`vpn.ingress_cidrs`, template `0.0.0.0/0`), because each user's certificate is what keeps strangers out. SSH and admin UI access (`vpn.admin_ingress_cidrs`) is empty in the template. The VPC range is always allowed, so anyone already on the VPN can reach it.

**Cluster API endpoint**

| Setting | Key | Template value |
|---|---|---|
| Reachable from the public internet | `cluster.public_endpoint` | `false` |
| Reachable from inside the VPC (VPN or bastion) | `cluster.private_endpoint` | `true` |

The template is **private only**: `kubectl` works from the bastion or over the VPN, and not directly from your laptop.

**Database (RDS)**

| Setting | Key | Template value |
|---|---|---|
| Instance class | `aws.database_instance_class` | `db.t4g.micro` |
| Storage (start / autoscale cap, GB) | `database.storage_gb` / `database.max_storage_gb` | `20` / `50` |
| Multi-AZ (standby and failover) | `database.multi_az` | `false` |
| Engine version | `database.version` | `17` |

## What goes in `secrets.yaml`

`generate_secrets.sh` fills the internal passwords and keys. These are the ones you enter yourself:

| Key (under `global.secrets`) | Feeds | Leave unused? |
|---|---|---|
| `smtp.password` | outbound email: notification service, aggregator, Keycloak, monitoring alerts | only if you have no working SMTP account |
| `msg91.authKey`, `msg91.templateId` | SMS OTP via MSG91 | yes, if the SMS provider is not MSG91 |
| `pinnacle.*` | SMS OTP via Pinnacle | yes, if the SMS provider is not Pinnacle |
| `muzztech.*` | SMS OTP via Muzztech | yes, if the SMS provider is not Muzztech |
| `raya.apiKey` | the aggregator's outbound key to the Raya voice channel | yes, if you do not use voice campaigns |
| `signals.googleMapsApiKey` | Signals UI map (browser) | no, if the map is used |
| `aggregator.googleMapsApiKey` | the aggregator's address autocomplete (browser) | yes, it falls back to the public Photon geocoder (see [Prerequisites](/deploy/local/prerequisites/)) |
| `signals.googleGeocodingApiKey` | Signals API server-side geocoding | no, if location features are used |
| `mappls.webKey`, `mappls.cloudKey` | maps and geocoding with Mappls | yes, if the map provider is not Mappls |
| `campaignManager.googleServiceAccountJson` | Campaign Manager's Google access | yes, if Campaign Manager is off |
| `monitoring.discordCriticalWebhook`, `discordWarningWebhook`, `discordInfoWebhook` | monitoring alerts to Discord | yes, if alerting is by email only |

For private images, also set `ghcr_username` and `ghcr_pat` at the end of the file.
