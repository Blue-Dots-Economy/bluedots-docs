---
title: AWS Deployment
description: Deploy the Blue Dots Helm charts onto a provisioned AWS EKS cluster, in the required order, and validate the result.
sidebar:
  order: 2
  attrs:
    class: bd-changed
changed_sections:
  - _top
  - 1-deploy-everything-except-the-aggregator
  - 2-set-actingorgid-then-deploy-the-aggregator
  - changing-configuration-later
  - worked-example-change-the-smtp-mailbox
  - more-changes
  - teardown
---

This is the second of two steps to run Blue Dots in the cloud. It assumes [AWS Infrastructure Setup](/deploy/cloud/aws-infrastructure/) is already done and `bash deploy_services.sh preflight` passes — this page installs the application charts onto that infrastructure.

For the architecture behind this flow, see [Infrastructure & Deployment Architecture](/get-started/architecture/infrastructure/); for how images get built and pinned, see [CI/CD & Build Pipeline](/guides/cicd-and-builds/).

## 1. Deploy everything except the Aggregator

Run every command from the `deploy/` folder of [bluedots-automation](https://github.com/Blue-Dots-Economy/bluedots-automation), with your instance folder set:

```bash
cd bluedots-automation/deploy
export INSTANCE_DIR=my-dev-cluster

bash deploy_services.sh create_namespaces_and_secrets
bash deploy_services.sh deploy_monitoring
bash deploy_services.sh deploy_common_services          # Kong + cert-manager + Redis + database setup
bash deploy_services.sh deploy_keycloak
bash deploy_services.sh deploy_notification_service     # email and SMS delivery
bash deploy_services.sh deploy_signals
bash deploy_services.sh deploy_search
```

For private images, set `imagePullSecret.private: true` in `global-images.yaml` and add `ghcr_username` and `ghcr_pat` to `secrets.yaml`.

The deploy fetches the app configs (schemas, consent text, email copy) into `$INSTANCE_DIR/app-configs/`. Do not reorder these commands: `keycloak` needs the database, and `signals` needs `keycloak`. Each command waits for its own pods, not for other releases, so check `common-services` first:

```bash
kubectl -n common-services get pods,pvc
```

The Aggregator deploys last on purpose — it needs one value that only exists once Signals is up.

## 2. Set `actingOrgId`, then deploy the Aggregator

Aggregator will not let anyone log in until this is set — it fails with `SIGNALSTACK_ORG_NOT_REGISTERED`.

```bash
ORG_ID=$(bash ../scripts/get-signalstack-org-id.sh)
echo "$ORG_ID"          # e.g. org_59102d50-...
```

Set the result in `$INSTANCE_DIR/global-values.yaml`:

```yaml
global:
  signalstack:
    actingOrgId: "<ORG_ID>"
```

Then deploy the Aggregator:

```bash
bash deploy_services.sh deploy_aggregator
```

Keycloak serves **both** verticals from the shared realm, so Signals logins depend on it too — realm import and admin bootstrap are covered in [Keycloak Setup](/deploy/configure/keycloak-setup/).

:::tip[One command instead]
`bash deploy_services.sh deploy_all_services` runs every release in order, with no pause for `actingOrgId`. It comes up healthy, but Aggregator logins fail until you complete step 2 and run `deploy_aggregator` again.
:::

Campaign Manager and Sunbird RC are off by default. To deploy them, or the S3 export, see the [deployment guide](https://github.com/Blue-Dots-Economy/bluedots-automation/blob/main/DEPLOYMENT.md).

## 3. Point DNS

```bash
kubectl -n common-services get svc common-services-kong-proxy \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Create a CNAME for each public hostname in `global-values.yaml` pointing at that address. TLS certificates issue automatically once DNS resolves — Let's Encrypt has to reach your hostname to verify it, so certificates stay pending until DNS is live.

## 4. Validate

```bash
helm list -A                          # every release deployed
kubectl get pods -A                   # everything Running/Ready
kubectl get certificate -A            # READY=True once ACME completes
curl -sI https://<your-signals-host>/ | head -1

# aggregator login works — fails with SIGNALSTACK_ORG_NOT_REGISTERED if step 2 was skipped
```

## Changing configuration later

Two more change classes, alongside [infrastructure changes](/deploy/cloud/aws-infrastructure/#changing-infrastructure-later). All files are in your instance folder:

| | 1. App setting | 2. Secret |
|---|---|---|
| **Examples** | SMTP host and port, rate limits, support email | mail password, MSG91 key, Google Maps key, Discord webhook |
| **Edit** | `global-values.yaml` or `<release>-overrides.yaml` | `secrets.yaml` |
| **Then run** | `deploy_<release>` | `deploy_<release>` |

### Worked example: change the SMTP mailbox

The mailbox name is a plain setting and the password is a secret, so this change touches both files.

```yaml
# global-values.yaml
_smtp_host:         &smtp_host         "smtp.gmail.com"
_smtp_port:         &smtp_port         587
_smtp_user:         &smtp_user         "noreply@yourdomain.org"
_smtp_from_display: &smtp_from_display "Blue Dots"
```

```yaml
# secrets.yaml
global:
  secrets:
    smtp:
      password: "your-app-password-here"
```

Several releases use the mailbox, so redeploy all of them:

```bash
bash deploy_services.sh deploy_common_services deploy_keycloak deploy_notification_service deploy_aggregator deploy_monitoring
```

Then check the pods and send a real email, for example by requesting a login OTP:

```bash
kubectl -n bd-notifications get pods
kubectl -n bd-notifications get deploy                        # pick the worker
kubectl -n bd-notifications logs deploy/<worker> -f --tail=50
```

An accepted or queued message means it worked. An SMTP `535` or `Invalid login` means the password is wrong.

### More changes

**App settings:**

| Change | Edit | Then run |
|---|---|---|
| Support email | `support_email` | `deploy_signals deploy_aggregator` |
| Admin emails | `_aggregator_admin_emails` | `deploy_aggregator` |
| API rate limits | `_api_rate_limit_*` | `deploy_signals deploy_search deploy_aggregator` |
| OTP rate limits | `_otp_rate_limit_enabled`, `_signals_otp_per_minute`, `_aggregator_otp_per_minute` | `deploy_signals deploy_keycloak` |
| Image tags | `global-images.yaml` | the matching `deploy_*` |
| Replicas, CPU, memory, autoscaling | `global-resources.yaml` | the matching `deploy_*` |

For new public hostnames, edit `_signals_public_hosts`, `_aggregator_host` or `_grafana_host`, then run `bash provision_infra.sh aws output-file apply`. If `_aggregator_host` changed, also run `bash provision_infra.sh aws storage apply`. Then redeploy `keycloak`, `signals`, `search` and `aggregator`, plus `monitoring` for Grafana.

**Secrets** (edit `secrets.yaml`, then redeploy):

| Secret (under `global.secrets`) | Redeploy |
|---|---|
| `smtp.password` | the releases in the example above |
| `msg91.authKey`, `msg91.templateId` | `deploy_keycloak deploy_notification_service deploy_aggregator` |
| `signals.googleMapsApiKey`, `signals.googleGeocodingApiKey` | `deploy_signals` |
| `aggregator.googleMapsApiKey` | `deploy_aggregator` |
| `monitoring.discord*Webhook` | `deploy_monitoring` |

Run each function as `bash deploy_services.sh <function>`. You can list several in one command.

### Roll back

```bash
helm -n signals history signals          # find the last good REVISION
helm -n signals rollback signals <N>
```

Then revert the edit in `global-values.yaml` or `secrets.yaml`. Otherwise the next deploy applies the change again.

## Teardown

```bash
bash deploy_services.sh cleanup_all_services    # helm releases and namespaces
bash provision_infra.sh aws destroy             # the AWS resources
```

`cleanup_all_services` leaves Campaign Manager and the S3 export. Remove them with `helm uninstall`.

:::danger
Deleting the `common-services` namespace deletes its PostgreSQL and Redis volumes, so all that data is destroyed. Back up first.
:::
