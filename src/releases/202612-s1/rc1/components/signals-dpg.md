---
repo: "signals-dpg"
tag: "202612-s1-rc1"
commit: "55485a959b9834d67fbac83738e8c45cfbf1592c"
base: "develop"
previous_tag: "202611-s2-rc1"
cut_at: "2026-12-16"
release_url: "https://github.com/Blue-Dots-Economy/signals-dpg/releases/tag/202612-s1-rc1"
prs:
  - number: 1029
    title: "promote: feature → develop (2026-12-15, sprint 202612-s1 close)"
    url: "https://github.com/Blue-Dots-Economy/signals-dpg/pull/1029"
  - number: 1033
    title: "promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)"
    url: "https://github.com/Blue-Dots-Economy/signals-dpg/pull/1033"
notes_missing: false
---
## Release Notes
**#1029 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
**Notifications**
- Signals no longer writes or sends its own emails and text messages. It tells notification-service what happened, and notification-service chooses the message and the channel. This covers sign-in codes, guardian codes, application emails, the welcome message and support requests. (#792)
- Text messages for the ALIMCO deployment go through notification-service's message rules, and the welcome message goes only to a verified phone number. (#792)
- Guardian phone numbers are now saved in one international format (+91…), and the welcome message uses the same format. (#792)

**Maps and location**
- A deployment can now use Mappls (MapmyIndia) for its map, address search and address lookup, alongside Google Maps and OpenStreetMap. One setting picks the browser map and another picks the server geocoder. A page never mixes two map services. (#999, #1000)
- Address lookups made when items are created can have their own daily limit. (#999)
- On OpenStreetMap deployments, "Get directions" on a desktop now opens OpenStreetMap. (#1000)
- The setup guide explains how to switch a deployment to Google Maps or Mappls and which key goes where. (#1002)

**Housekeeping**
- The one-off guardian phone backfill no longer ships with the API; it runs from the separate one-off scripts repo. (#1028)

**#1033 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
**Profile verification**
- Signals can now store a coordinator's signed check of a profile. Each profile carries a status, Verified or Pending verification, and profile reads and search return it. Nothing changes for a network until its verification settings turn it on (#1008).
- If someone edits a required detail that was checked, the profile goes back to Pending. A changed optional detail keeps the profile Verified, and that detail goes on the coordinator's Needs Review list (#1008).
- A green "Verified" tag appears on profile cards, map pin cards and the profile window, and the list view gets a "Verified only" filter (#1009).
- On their own profile form, people see their Verified or Pending badge, which details are "Required for verification", and a warning before a change removes the badge. Text is in English, Hindi and Kannada (#1009).
- The design document, an example settings file with verification off, and the new deployment settings (#1010).

## In Plain Terms
**#1029 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
Signals now hands all its emails and text messages to the shared notification service, so message wording and channels are managed in one place. Each deployment can also choose MapmyIndia for its map and address search, alongside Google Maps and OpenStreetMap. Guardian phone numbers are now saved in one consistent format.

**#1033 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
Coordinators can now confirm that a person's details are correct, and Signals keeps that confirmation. People and visitors can see which profiles are verified and can filter to only those. If a person edits a confirmed detail, the Verified mark comes off until it is checked again, so the mark can be trusted. Nothing changes until a deployment switches verification on.

## Breaking changes / config
**#1029 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
- **Notification settings removed.** Signals now calls notification-service with its Keycloak service client (`KEYCLOAK_API_CLIENT_ID` / `KEYCLOAK_API_CLIENT_SECRET`) and keeps `NOTIFICATION_SERVICE_ENDPOINT`. These settings are no longer read and can be removed: `NOTIFICATION_SERVICE_KEY_ID`, `NOTIFICATION_SERVICE_SECRET`, `SMS_TEMPLATE_ID`, `SMS_MESSAGES_PATH`, `EMAIL_MESSAGES_PATH`, `NOTIFICATION_FROM_EMAIL` and `NOTIFICATION_REPLY_TO`. Sender identity and message wording now live in notification-service. The per-network message catalogue is generated into Blue-Dots-Economy/bluedots-schemas. (#792)
- **Guardian phone backfill, once per environment after deploying.** Run the one-off guardian phone backfill tool (`signals-guardian-ref-backfill` in Blue-Dots-Economy/adhoc-scripts#37; dry run first, then with `--apply`). It needs the API's database connection and PII key, and a connection to the Signals database. It converts guardian phone numbers saved before this release to the international format, so each guardian's ward count includes wards linked before the change. The tool is not part of this release. (#792, #1028)
- **Guardian email is now checked as an email address** on the two guardian consent endpoints, and the API description says so. Before, any non-empty text was accepted. (#792)
- **`MAP_PROVIDER`** (new, server) picks the geocoder: `leaflet` (Photon), `google-maps` or `mappls`. The API refuses to start when the chosen provider has no key. Left unset, the old rule still applies for one release (Google when `GOOGLE_GEOCODING_API_KEY` is set, otherwise Photon), and a warning is logged. Set it explicitly. (#999)
- **`MAP_PROVIDER_API_KEY`** (new, server) replaces `GOOGLE_GEOCODING_API_KEY`. **`MAP_GEOCODER_URL`** (new, server) replaces `PHOTON_URL`. The old names still work for one release, with a warning. If neither URL is set on a `leaflet` deployment, the public Photon server is used and a warning is logged; it is not meant for production traffic. (#999)
- **`GEO_CREATE_DAILY_CAP`** (new, optional, server): the number of live address lookups per day (UTC) for item creation. Unset means no limit. `GEO_CACHE_TTL_SECONDS` and `GEO_CACHE_NEGATIVE_TTL_SECONDS` now accept `0`. (#999)
- **Browser map settings.** `VITE_MAP_PROVIDER` picks the map and address search; an unknown value shows no map and no search. `VITE_MAP_PROVIDER_API_KEY` replaces `VITE_GOOGLE_MAPS_API_KEY`. `VITE_MAP_SEARCH_URL` replaces `VITE_PHOTON_URL`. `VITE_MAP_TILES_URL` sets the OpenStreetMap tile server. Old names still work for one release. When the URLs are unset, the public servers are used with a console warning. (#1000, #1002)
- **Mappls needs two keys and an account change.** It needs a web application key in the browser (`VITE_MAP_PROVIDER_API_KEY`) and a cloud application key on the server (`MAP_PROVIDER_API_KEY`). Before deploying, ask Mappls to turn on coordinates for both: Place Details on the web application and Geocode on the cloud application. Without them, addresses get no point and the server logs a configuration error. The Mappls dark map stays light until Mappls enables its night style. (#999, #1000, #1002)
- Deployment values (Helm) for the map settings come through bluedots-automation. (#1002)

**#1033 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
- **Database migrations `0021` and `0022`.** These add a new table for verification records, plus a verification status column (default `pending`), an upload reference column and an index on profiles. Both are additive. The new column has a constant default, so adding it does not rewrite existing data (#1008).
- **New settings `VERIFICATION_HASH_KEY`, `VERIFICATION_DID_HOST` and `VERIFICATION_DID_FETCH_BASE_URL`.** These are needed only when the network's verification settings file turns verification on. With verification on and any of them empty, Signals refuses to start. Leave them empty to keep verification off (#1010).
- **The hash key must never change once set.** A new key makes every verified profile look edited, so all of them drop back to Pending (#1010).
- **New verification settings file (`config.json`) beside the network file.** Without it, verification is off. A deployment that loads its network settings from a remote address has verification off (#1008).
- **New API `POST /api/v1/aggregator/item/verification/attach`**, used by the aggregator portal. Profile responses gain a verification status. No routes were removed (#1008).

## What users will notice
**#1029 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
- On deployments set up for MapmyIndia, the map, address suggestions and the "Powered by Mappls" line come from MapmyIndia.
- On OpenStreetMap deployments, "Get directions" on a desktop opens OpenStreetMap.
- Emails and text messages may read slightly differently, because notification-service now supplies the wording.
- New users get the welcome text message only when their phone number is verified.

**#1033 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
- Nothing, until verification is switched on for a profile type.
- Once it is on: a green "Verified" tag on profile cards, and a "Verified only" option in the list filters.
- On their own profile: a Verified or Pending verification badge, a "Required for verification" label on checked details, and a warning when changing one of them.

## Deploy ordering
**#1029 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
- Deploy notification-service with its notify endpoint (Blue-Dots-Economy/notification-service#147) and its message catalogue (Blue-Dots-Economy/bluedots-schemas) before this release, because Signals no longer sends messages itself. (#792)
- Apply the Keycloak and deployment changes in Blue-Dots-Economy/bluedots-automation#260 and the sign-in code change in Blue-Dots-Economy/keycloak-otp-authenticator#9 in the same rollout, so the Signals service client can call notification-service and sign-in codes keep arriving. (#792)
- After this release is live in an environment, run the one-off guardian phone backfill (`signals-guardian-ref-backfill` in the one-off scripts repo, Blue-Dots-Economy/adhoc-scripts#37) once there: dry run first, then `--apply`. Before it runs, guardians whose number was saved in the old format can link more wards than the limit allows. (#792, #1028)
- For a Mappls deployment, Mappls must enable coordinates on both keys before the Signals release with `MAP_PROVIDER=mappls` goes live. (#999)

**#1033 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
- The bluedots-schemas verification settings files (Blue-Dots-Economy/bluedots-schemas#64) come before or with this release. Without them verification simply stays off.
- Deploy this release (migration `0022`) before signals-search (Blue-Dots-Economy/signals-search#239), because search reads the new verification status column and fails without it.
- Deploy this release before the aggregator portal (Blue-Dots-Economy/aggregator-dpg#1237 to #1241), because the portal sends verifications to the new attach API.
- To switch verification on: first deploy the identity service and the per-deployment key (Blue-Dots-Economy/bluedots-automation#406, #407), then fill in the three settings above.
