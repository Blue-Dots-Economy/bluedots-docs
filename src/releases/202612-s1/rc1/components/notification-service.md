---
repo: "notification-service"
tag: "202612-s1-rc1"
commit: "92e59fcefd0577a876f39a9d7ae5e6e80af56b2d"
base: "develop"
previous_tag: "202611-s2-rc1"
cut_at: "2026-12-16"
release_url: "https://github.com/Blue-Dots-Economy/notification-service/releases/tag/202612-s1-rc1"
prs:
  - number: 225
    title: "promote: feature → develop (2026-12-15, sprint 202612-s1 close)"
    url: "https://github.com/Blue-Dots-Economy/notification-service/pull/225"
notes_missing: false
---
## Release Notes
**Sending and delivery**
- notification-service now sends every email and SMS on the platform and keeps a record of each message, so a message survives a restart and its delivery status can be checked. (#147)
- Other services send through one new endpoint, `POST /v1/notify`, signed in with a Keycloak service token. The old `/notify` endpoint still works in this release. (#147)
- Login and guardian codes get their own lane and a reserved share of the SMS quota, so a large email send no longer delays them. Login codes are never stored. (#147)

**Templates and policies**
- Message wording (templates) and the channel used for each event (policies) now live in notification-service. They are loaded from a per-network catalogue and can be changed through an admin API. (#147)

**SMS vendors**
- Muzztech can now be chosen as the SMS vendor for a deployment, alongside MSG91 and Pinnacle. It sends through `POST /v1/notify` only. (#216)

**Housekeeping**
- How long message records are kept can be set per cluster (90 days by default). The container health check now uses the metrics route, and the API reference page is off unless turned on. (#147)

## In Plain Terms
Every email and text message on the platform now goes through one service, which keeps a record of what was sent and whether it arrived. Login codes jump the queue, so a big email send cannot hold them up. Message wording is now stored in that service and can be changed without a new release. Deployments can also send text messages through a third provider, Muzztech.

## Breaking changes / config
- Postgres is now required. notification-service refuses to start without `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` and `DATABASE_SSL` (`disable` or `require`). The database needs the `pg_partman` extension. Database migrations run automatically when the service starts. bluedots-automation#260 deploys the database and settings. (#147)
- `REDIS_PASSWORD` is now required. The service refuses to start without it. `REDIS_ALLOW_NO_AUTH=true` is only for local runs and CI. (#147)
- `NS_AUDIT_RETENTION_DAYS`: how many days message records are kept. Default 90, allowed 31 to 3650, read at start-up. Records are dropped in whole months, so one can stay up to about a month longer. (#147)
- Sign-in for the new endpoint: set `NS_KEYCLOAK_ISSUER`, which turns it on. When it is set, `NS_AUTH_ALLOWED_AZP` (the client ids allowed to send) is required. `NS_AUTH_AUDIENCE` defaults to `notification-service`, and `NS_KEYCLOAK_JWKS_URI` is optional. (#147)
- Templates and policies: `NS_NETWORK` (required for the admin API and for seeding), the optional `NS_SEED_FILE`, `NS_DEFAULT_LOCALE` (default `en`), and the optional shared content file `NS_CONTENT_FILE` with `NS_CONTENT_RELOAD_MS` (default 30000). `NS_RESOLVE_CACHE_TTL_MS` is optional (default 60000). (#147)
- Email sent through `POST /v1/notify` needs `EMAIL_FROM_ADDRESS`. `EMAIL_FROM_NAME` defaults to the address. (#147)
- New optional tuning, with defaults: worker loops per priority (`WORKER_URGENT_CONCURRENCY`, `WORKER_NORMAL_CONCURRENCY`, `WORKER_BULK_CONCURRENCY`); vendor quotas `RATE_SMS_*`, `RATE_EMAIL_*`, `RATE_WHATSAPP_*` (defaults: SMS 100/40, email 100/50, WhatsApp 100/10); `RATE_URGENT_SHARE` (0.2); `RATE_LIMIT_DEFER_MS` (250); `PROVIDER_TIMEOUT_MS` (10000); `URGENT_DEFAULT_DEADLINE_S` (600). (#147)
- `NS_DOCS_ENABLED`: the API reference page and `/openapi.json` are now served only when this is `true`. Leave it unset when deployed. The container health check now calls `/metrics`. (#147)
- Muzztech: `SMS_PROVIDER=muzztech` selects it. It needs `MUZZTECH_API_KEY` (secret) and `MUZZTECH_SENDER_NAME`. `MUZZTECH_BASE_URL` is optional. A template row's own sender id takes priority over `MUZZTECH_SENDER_NAME`. Muzztech templates are rows in the template registry, not settings. A send through the old `/notify` endpoint fails when Muzztech is selected. Muzztech accepts an unknown template id and fails it later, so check delivery status after go-live, not only "sent". (#216)

## What users will notice
- Login codes by SMS and email arrive promptly even while a large batch of emails is going out.

## Deploy ordering
- Deploy bluedots-automation#260 with this repo or before it. #260 provides the Postgres database and the settings, and without them notification-service does not start. (#147)
- Deploy this repo before Blue-Dots-Economy/signals-dpg#792 and Blue-Dots-Economy/keycloak-otp-authenticator#9. Both send through `POST /v1/notify`, which only this release has. (#147)
- For a deployment that uses Muzztech, deploy bluedots-automation#373 (Muzztech settings) and Blue-Dots-Economy/bluedots-schemas#65 (the Muzztech code templates in the catalogue) together with this repo. (#216)
- Merge notification-service#157 and bluedots-automation#273 only after every environment sends through `POST /v1/notify`. Both stay open and are not in this promotion.
