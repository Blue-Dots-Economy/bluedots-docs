---
tag: '202612-s1-rc1'
---

## Summary

Coordinators can verify participant profiles, every email and text message now goes through one shared notification service, and deployments can use MapmyIndia maps.

signals-dpg, aggregator-dpg, notification-service and signals-search cut this candidate, and every repo carried notes. It also lets the network admin run its own team and removes the built-in Default organisation.

## Release Notes

**Profile verification**
- Coordinators can verify a participant's profile in the aggregator portal. Each check is signed in the name of the coordinator's organisation and stored in Signals. The portal stops if the profile changed after the screen opened, or if a required detail is empty. (Blue-Dots-Economy/aggregator-dpg#1237, Blue-Dots-Economy/signals-dpg#1008)
- Each profile carries a status, Verified or Pending verification, and profile reads and search return it. Nothing changes for a domain until its verification settings turn it on. (Blue-Dots-Economy/signals-dpg#1008, Blue-Dots-Economy/signals-search#239)
- If someone edits a required detail that was checked, the profile goes back to Pending. A changed optional detail keeps the profile Verified and puts that detail on the coordinator's Needs Review list. (Blue-Dots-Economy/signals-dpg#1008)
- Bulk uploads take a "details verified" confirmation, required or optional per participant type. Confirmed rows are marked verified, and the upload results count the rows that were verified, missing a detail, or not recorded. (Blue-Dots-Economy/aggregator-dpg#1237, Blue-Dots-Economy/aggregator-dpg#1238)
- The participant list gets All / Needs Review / Verified tabs and a Verify button, and the Verify popup marks empty, changed and new details. Text is in English, Hindi and Kannada. (Blue-Dots-Economy/aggregator-dpg#1240)
- Profile cards, map pin cards and the profile window show a green "Verified" tag, the list view gets a "Verified only" filter, and people see their own badge and a warning before a change removes it. (Blue-Dots-Economy/signals-dpg#1009)
- A search request can ask for verified profiles only, and every result says whether the profile is verified or pending. Requests without the flag return the same results as before. (Blue-Dots-Economy/signals-search#239)
- Coordinators get the permission to verify and organisation onboarders lose it. Every newly approved organisation gets its signing identity in the background, without blocking the approval. (Blue-Dots-Economy/aggregator-dpg#1237)
- Design and operator guides, example settings with verification off, the deployment settings and an optional local signing service for development. (Blue-Dots-Economy/aggregator-dpg#1241, Blue-Dots-Economy/signals-dpg#1010)

**Notifications**
- notification-service now sends every email and text message on the platform and keeps a record of each one, so a message survives a restart and its delivery status can be checked. (Blue-Dots-Economy/notification-service#147)
- Signals no longer writes or sends its own messages. It tells notification-service what happened, and notification-service picks the wording and the channel for sign-in codes, guardian codes, application emails, the welcome message and support requests. (Blue-Dots-Economy/signals-dpg#792, Blue-Dots-Economy/notification-service#147)
- Other services send through one new signed-in endpoint. The old endpoint still works in this candidate. (Blue-Dots-Economy/notification-service#147)
- Login and guardian codes get their own lane and a reserved share of the text message quota, so a large email send no longer delays them. Login codes are never stored. (Blue-Dots-Economy/notification-service#147)
- Message wording and the channel for each event live in notification-service, loaded from a per-domain catalogue and editable through an admin API. (Blue-Dots-Economy/notification-service#147)
- Muzztech can be chosen as a deployment's text message provider, alongside MSG91 and Pinnacle. (Blue-Dots-Economy/notification-service#216)
- The welcome message goes only to a verified phone number, and ALIMCO text messages follow notification-service's message rules. (Blue-Dots-Economy/signals-dpg#792)
- Guardian phone numbers are saved in one international format (+91…). (Blue-Dots-Economy/signals-dpg#792)

**Organisations and the network admin**
- The network admin can set up its own team once from the console. It works like any other organisation: the network admin invites coordinators and gets its own coordinator account, so it can onboard participants itself. The team passes to a new network admin. (Blue-Dots-Economy/aggregator-dpg#1234, Blue-Dots-Economy/aggregator-dpg#1235)
- The network admin can start voice and email campaigns for anyone in the network. Downloading personal details stays off for the network admin. (Blue-Dots-Economy/aggregator-dpg#1224)
- The built-in Default organisation is removed, and every organisation works the same way in the API and the console. The upgrade deletes it only when nothing is left in it; otherwise the upgrade stops and changes nothing. (Blue-Dots-Economy/aggregator-dpg#1242, Blue-Dots-Economy/aggregator-dpg#1243)
- The organisation docs explain how to check and empty the Default organisation before an upgrade. (Blue-Dots-Economy/aggregator-dpg#1244)

**Maps and location**
- A deployment can use Mappls (MapmyIndia) for its map, address search and address lookup, alongside Google Maps and OpenStreetMap. Aggregator forms search with the same provider, so a page never mixes two map services. (Blue-Dots-Economy/signals-dpg#999, Blue-Dots-Economy/signals-dpg#1000, Blue-Dots-Economy/aggregator-dpg#1233)
- Address lookups made when items are created can have their own daily limit. (Blue-Dots-Economy/signals-dpg#999)
- On OpenStreetMap deployments, "Get directions" on a desktop opens OpenStreetMap. (Blue-Dots-Economy/signals-dpg#1000)
- The setup guide explains how to switch a deployment to Google Maps or Mappls and which key goes where. (Blue-Dots-Economy/signals-dpg#1002)

**Housekeeping**
- The one-off guardian phone backfill moved out of the Signals API into the separate one-off scripts repo. (Blue-Dots-Economy/signals-dpg#1028)
- How long message records are kept can be set per cluster, the notification-service health check uses the metrics route, and its API reference page is off unless turned on. (Blue-Dots-Economy/notification-service#147)
- The local and test sign-in setup for the aggregator includes the notification service, which the end-to-end notification tests need. (Blue-Dots-Economy/aggregator-dpg#834)

## In Plain Terms

Coordinators can now check a person's profile and mark it Verified, and people searching can choose to see only verified profiles. All emails and text messages now go through one shared service, which records what was sent and sends login codes first. The network admin can set up its own team and run call and email campaigns, and the old built-in Default organisation is gone. Deployments can also use MapmyIndia maps and the Muzztech text message provider.

## Breaking changes / config

- Aggregator database migration 0041 deletes the Default organisation, and only when nothing uses it. If coordinators, their work or child organisations are still in it, the migration stops with a count per table, changes nothing, and the API does not start. Move them out first with the coordinator organisation move script (Blue-Dots-Economy/adhoc-scripts#32), check the owner with the read-only check in the organisation docs, and take a database snapshot first, because rolling back needs it. (Blue-Dots-Economy/aggregator-dpg#1242, Blue-Dots-Economy/aggregator-dpg#1244)
- On its first start after the upgrade, the aggregator API deletes the Default organisation's group in the login server (Keycloak), once. (Blue-Dots-Economy/aggregator-dpg#1242)
- The instance upgrade tool refuses instances whose coordinators have no organisation. Those instances upgrade in two steps, as the instance upgrade runbook describes. (Blue-Dots-Economy/aggregator-dpg#1242, Blue-Dots-Economy/aggregator-dpg#1244)
- `DEFAULT_ORG_OWNER_EMAIL` is removed from the aggregator. A value that is still set is ignored. (Blue-Dots-Economy/aggregator-dpg#1242, Blue-Dots-Economy/aggregator-dpg#1244)
- Aggregator organisation responses replace `is_default` with `is_network_admin_org`. Clients that read `is_default` must change. (Blue-Dots-Economy/aggregator-dpg#1242, Blue-Dots-Economy/aggregator-dpg#1243)
- New aggregator route `POST /v1/org/home/setup` sets up the network admin's team. It needs no database change, role or setting. (Blue-Dots-Economy/aggregator-dpg#1234)
- Aggregator database migrations `0042` to `0045` give coordinators the verify permission, add the upload confirmation and counters to bulk uploads, add an index, and remove the verify permission from organisation onboarders. All are additive or idempotent. (Blue-Dots-Economy/aggregator-dpg#1237)
- Signals database migrations `0021` and `0022` add a table for verification records and, on profiles, a verification status column (default `pending`), an upload reference column and an index. Both are additive and do not rewrite existing data. signals-search reads the new column. (Blue-Dots-Economy/signals-dpg#1008, Blue-Dots-Economy/signals-search#239)
- Verification settings, needed only when a participant type's verification settings turn verification on: Signals reads `VERIFICATION_HASH_KEY`, `VERIFICATION_DID_HOST` and `VERIFICATION_DID_FETCH_BASE_URL` and refuses to start if verification is on and any is empty. The aggregator API and worker read `CREDENTIAL_SERVICE`, `SUNBIRD_RC_URL` and `SUNBIRD_RC_DID_HOST`, and `SUNBIRD_RC_DID_HOST` must match the value Signals uses. (Blue-Dots-Economy/signals-dpg#1010, Blue-Dots-Economy/aggregator-dpg#1237, Blue-Dots-Economy/aggregator-dpg#1241)
- `VERIFICATION_HASH_KEY` must never change once set. A new key makes every verified profile look edited, so all of them drop back to Pending. (Blue-Dots-Economy/signals-dpg#1010)
- New aggregator tuning settings with defaults: `SUNBIRD_RC_TIMEOUT_MS` (5000), `VERIFY_ATTEMPTS` (2), `VERIFY_RETRY_DELAY_MS` (300), `BULK_VERIFY_ATTEMPTS` (3), `BULK_VERIFY_RETRY_BASE_MS` (1000). (Blue-Dots-Economy/aggregator-dpg#1237, Blue-Dots-Economy/aggregator-dpg#1238)
- Signals reads a new verification settings file (`config.json`) beside the `network.json` file. Without it, verification is off. A deployment that loads its domain settings from a remote address has verification off. (Blue-Dots-Economy/signals-dpg#1008)
- The aggregator writes the bulk-upload confirmation to the consent log only once the deployment's consent text includes the verification statement from bluedots-schemas (Blue-Dots-Economy/bluedots-schemas#64). (Blue-Dots-Economy/aggregator-dpg#1237)
- New verification APIs: Signals adds `POST /api/v1/aggregator/item/verification/attach` and returns a verification status on profiles. The aggregator adds `GET /v1/participants/{itemId}/verification` and `POST /v1/participants/{itemId}/verify`, and `/v1/aggregator-config` returns verification settings and field labels per participant type. No routes were removed. (Blue-Dots-Economy/signals-dpg#1008, Blue-Dots-Economy/aggregator-dpg#1237)
- signals-search `POST /v1/search` takes an optional `verified` flag, and each result gains `verification_status` (`pending` or `verified`). The result cache key changed, so earlier cached entries are ignored and need no action. (Blue-Dots-Economy/signals-search#239)
- notification-service now needs Postgres with the `pg_partman` extension and refuses to start without `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` and `DATABASE_SSL` (`disable` or `require`). Migrations run when the service starts. Blue-Dots-Economy/bluedots-automation#260 deploys the database and settings. (Blue-Dots-Economy/notification-service#147)
- notification-service now needs `REDIS_PASSWORD` and refuses to start without it. `REDIS_ALLOW_NO_AUTH=true` is only for local runs and CI. (Blue-Dots-Economy/notification-service#147)
- `NS_AUDIT_RETENTION_DAYS` sets how many days notification-service keeps message records: default 90, allowed 31 to 3650, read at start-up. Records are dropped in whole months, so one can stay up to about a month longer. (Blue-Dots-Economy/notification-service#147)
- Setting `NS_KEYCLOAK_ISSUER` turns on sign-in for the new notification-service endpoint, and then `NS_AUTH_ALLOWED_AZP` (the client ids allowed to send) is required. `NS_AUTH_AUDIENCE` defaults to `notification-service`, and `NS_KEYCLOAK_JWKS_URI` is optional. (Blue-Dots-Economy/notification-service#147)
- notification-service templates and policies: `NS_NETWORK` is required for the admin API and seeding. `NS_SEED_FILE`, `NS_CONTENT_FILE`, `NS_DEFAULT_LOCALE` (default `en`), `NS_CONTENT_RELOAD_MS` (default 30000) and `NS_RESOLVE_CACHE_TTL_MS` (default 60000) are optional. (Blue-Dots-Economy/notification-service#147)
- Email sent through the new notification-service endpoint needs `EMAIL_FROM_ADDRESS`. `EMAIL_FROM_NAME` defaults to the address. (Blue-Dots-Economy/notification-service#147)
- New optional notification-service tuning with defaults: `WORKER_URGENT_CONCURRENCY`, `WORKER_NORMAL_CONCURRENCY`, `WORKER_BULK_CONCURRENCY`; `RATE_SMS_*`, `RATE_EMAIL_*`, `RATE_WHATSAPP_*` (SMS 100/40, email 100/50, WhatsApp 100/10); `RATE_URGENT_SHARE` (0.2); `RATE_LIMIT_DEFER_MS` (250); `PROVIDER_TIMEOUT_MS` (10000); `URGENT_DEFAULT_DEADLINE_S` (600). (Blue-Dots-Economy/notification-service#147)
- notification-service serves its API reference page and `/openapi.json` only when `NS_DOCS_ENABLED` is `true`. Leave it unset when deployed. The container health check now calls `/metrics`. (Blue-Dots-Economy/notification-service#147)
- `SMS_PROVIDER=muzztech` selects Muzztech in notification-service. It needs `MUZZTECH_API_KEY` (secret) and `MUZZTECH_SENDER_NAME`, and `MUZZTECH_BASE_URL` is optional. Muzztech templates are rows in the template registry, and a row's own sender id overrides `MUZZTECH_SENDER_NAME`. Sends through the old endpoint fail when Muzztech is selected. Muzztech accepts an unknown template id and fails it later, so check delivery status after go-live. (Blue-Dots-Economy/notification-service#216)
- Signals no longer reads `NOTIFICATION_SERVICE_KEY_ID`, `NOTIFICATION_SERVICE_SECRET`, `SMS_TEMPLATE_ID`, `SMS_MESSAGES_PATH`, `EMAIL_MESSAGES_PATH`, `NOTIFICATION_FROM_EMAIL` or `NOTIFICATION_REPLY_TO`; they can be removed. It calls notification-service with its Keycloak service client (`KEYCLOAK_API_CLIENT_ID`, `KEYCLOAK_API_CLIENT_SECRET`) and keeps `NOTIFICATION_SERVICE_ENDPOINT`. The per-domain message catalogue is generated into bluedots-schemas. (Blue-Dots-Economy/signals-dpg#792)
- Run the guardian phone backfill once per environment after Signals is deployed: `signals-guardian-ref-backfill` in Blue-Dots-Economy/adhoc-scripts#37, dry run first, then with `--apply`. It needs the Signals API's database connection and PII key. It converts guardian phone numbers saved before this release to the international format, so each guardian's ward count includes wards linked earlier. (Blue-Dots-Economy/signals-dpg#792, Blue-Dots-Economy/signals-dpg#1028)
- The two Signals guardian consent endpoints now check the guardian email as an email address. Before, any non-empty text was accepted. (Blue-Dots-Economy/signals-dpg#792)
- Signals server map settings: `MAP_PROVIDER` picks the geocoder (`leaflet` for Photon, `google-maps` or `mappls`), and the API refuses to start when that provider has no key. `MAP_PROVIDER_API_KEY` replaces `GOOGLE_GEOCODING_API_KEY` and `MAP_GEOCODER_URL` replaces `PHOTON_URL`. Unset values fall back to the old names and rules for one release with a warning, and a `leaflet` deployment with no URL uses the public Photon server, which is not meant for production traffic. (Blue-Dots-Economy/signals-dpg#999)
- Signals `GEO_CREATE_DAILY_CAP` (optional) limits live address lookups per day (UTC) for item creation; unset means no limit. `GEO_CACHE_TTL_SECONDS` and `GEO_CACHE_NEGATIVE_TTL_SECONDS` now accept `0`. (Blue-Dots-Economy/signals-dpg#999)
- Signals browser map settings: `VITE_MAP_PROVIDER` picks the map and address search, and an unknown value shows no map and no search. `VITE_MAP_PROVIDER_API_KEY` replaces `VITE_GOOGLE_MAPS_API_KEY`, `VITE_MAP_SEARCH_URL` replaces `VITE_PHOTON_URL`, and `VITE_MAP_TILES_URL` sets the OpenStreetMap tile server. Old names work for one release, and unset URLs fall back to the public servers with a console warning. Helm values come through bluedots-automation. (Blue-Dots-Economy/signals-dpg#1000, Blue-Dots-Economy/signals-dpg#1002)
- Aggregator web map settings: `MAP_PROVIDER` picks address search (`leaflet`, `google-maps` or `mappls`). Blank means Google when `GOOGLE_MAPS_API_KEY` is set, otherwise Photon. Set it to match Signals. With `mappls`, set `MAPPLS_WEB_KEY`, a browser key that reaches the browser by design, so restrict it to the deployment's domain in the Mappls console. `MAPPLS_SEARCH_TIMEOUT_MS` is optional (default 8000 ms). (Blue-Dots-Economy/aggregator-dpg#1233)
- Mappls needs a web application key in the browser and a cloud application key on the Signals server. Before deploying, ask Mappls to turn on coordinates for both: Place Details on the web key and Geocode on the cloud key. Without them, addresses get no point and the server logs a configuration error. The Mappls dark map stays light until Mappls enables its night style. (Blue-Dots-Economy/signals-dpg#999, Blue-Dots-Economy/signals-dpg#1000, Blue-Dots-Economy/signals-dpg#1002)

## What users will notice

- Nothing about verification changes until it is switched on for a participant type.
- Once verification is on, coordinators see All / Needs Review / Verified tabs, a Verification column and a Verify button in the participant list. The Verify popup groups details under "Required for verification" and "Optional" and marks Changed and new details.
- Once verification is on, bulk upload shows a "details verified" checkbox, and Recent uploads shows how many rows were verified.
- Organisation onboarders no longer have the verify action. Coordinators do.
- Once verification is on, profile cards show a green "Verified" tag, and the list filters offer "Verified only".
- On their own profile, people see a Verified or Pending verification badge, a "Required for verification" label on checked details, and a warning before changing one of them.
- The network admin sees a "Set up my team" page in the console until its team exists. After setup, "My Team" lists its own account and invited coordinators, and "Onboard participants" appears in the menu.
- After a change of network admin, the new admin can add itself to the team from "My Team".
- The console no longer shows a Default organisation. No organisation is pinned to the bottom of the organisations list, and every organisation counts in the totals.
- On deployments set up for MapmyIndia, the map and address suggestions come from MapmyIndia, with "Powered by Mappls" under the list.
- On OpenStreetMap deployments, "Get directions" on a desktop opens OpenStreetMap.
- Emails and text messages may read slightly differently, because notification-service now supplies the wording.
- New users get the welcome text message only when their phone number is verified.
- Login codes by text message and email arrive promptly even while a large batch of emails is going out.

## Deploy ordering

- Deploy Blue-Dots-Economy/bluedots-automation#260 before or with notification-service (Blue-Dots-Economy/notification-service#147), because it provides the database, the settings and the Keycloak clients that notification-service needs to start.
- Deploy notification-service (Blue-Dots-Economy/notification-service#147) and its message catalogue in bluedots-schemas before signals-dpg (Blue-Dots-Economy/signals-dpg#792) and Blue-Dots-Economy/keycloak-otp-authenticator#9, because both send through the new endpoint and Signals no longer sends messages itself.
- Deploy signals-dpg (Blue-Dots-Economy/signals-dpg#792) and Blue-Dots-Economy/keycloak-otp-authenticator#9 in the same rollout, so sign-in codes keep arriving.
- Deploy signals-dpg (Blue-Dots-Economy/signals-dpg#1008, migration `0022`) before signals-search (Blue-Dots-Economy/signals-search#239), because search reads the new verification status column and fails without it.
- Deploy signals-dpg (Blue-Dots-Economy/signals-dpg#1008) before aggregator-dpg (Blue-Dots-Economy/aggregator-dpg#1237), because the portal sends each verification to the new Signals attach API.
- Empty each instance's Default organisation with Blue-Dots-Economy/adhoc-scripts#32 before deploying aggregator-dpg (Blue-Dots-Economy/aggregator-dpg#1242), because migration 0041 otherwise stops the API from starting.
- Deploy the aggregator-dpg API and web images together (Blue-Dots-Economy/aggregator-dpg#1242, Blue-Dots-Economy/aggregator-dpg#1243), because the previous console expects the removed Default organisation field.
- For Mappls, Mappls must turn on coordinates for both keys before signals-dpg goes live with `MAP_PROVIDER=mappls` (Blue-Dots-Economy/signals-dpg#999). Deploy Blue-Dots-Economy/bluedots-automation#364 with signals-dpg (Blue-Dots-Economy/signals-dpg#999, Blue-Dots-Economy/signals-dpg#1000) and aggregator-dpg (Blue-Dots-Economy/aggregator-dpg#1233), and set the same map provider for both, so a page never mixes two map services.
- For Muzztech, deploy Blue-Dots-Economy/bluedots-automation#373 and Blue-Dots-Economy/bluedots-schemas#65 with notification-service (Blue-Dots-Economy/notification-service#216), because they carry the Muzztech settings and code templates.
- To switch verification on, deploy Blue-Dots-Economy/bluedots-schemas#64 and the identity service with its settings (Blue-Dots-Economy/bluedots-automation#406, Blue-Dots-Economy/bluedots-automation#407) first, then fill in the verification settings in signals-dpg (Blue-Dots-Economy/signals-dpg#1010) and aggregator-dpg (Blue-Dots-Economy/aggregator-dpg#1241), because both read the identity host from them.
- After the identity service is set up, run Blue-Dots-Economy/adhoc-scripts#35 and Blue-Dots-Economy/adhoc-scripts#36, because they create signing identities for existing organisations and flag newly added verification fields that aggregator-dpg (Blue-Dots-Economy/aggregator-dpg#1237) relies on.
- After signals-dpg (Blue-Dots-Economy/signals-dpg#792) is live in an environment, run the guardian phone backfill (Blue-Dots-Economy/adhoc-scripts#37) once there, because until it runs, guardians whose number was saved in the old format can link more wards than the limit allows.
- Merge Blue-Dots-Economy/notification-service#157 and Blue-Dots-Economy/bluedots-automation#273 only after every environment sends through the new notification-service endpoint (Blue-Dots-Economy/notification-service#147), because they remove the old one. Neither is in this candidate.
