---
repo: "signals-dpg"
tag: "202612-s1-rc1"
commit: "1ed524396221048e75283e6cfae55d4e0bf4e712"
base: "develop"
previous_tag: "202611-s2-rc1"
cut_at: "2026-12-16"
release_url: "https://github.com/Blue-Dots-Economy/signals-dpg/releases/tag/202612-s1-rc1"
prs:
  - number: 1029
    title: "promote: feature → develop (2026-12-15, sprint 202612-s1 close)"
    url: "https://github.com/Blue-Dots-Economy/signals-dpg/pull/1029"
notes_missing: false
---
## Release Notes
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

## In Plain Terms
Signals now hands all its emails and text messages to the shared notification service, so message wording and channels are managed in one place. Each deployment can also choose MapmyIndia for its map and address search, alongside Google Maps and OpenStreetMap. Guardian phone numbers are now saved in one consistent format.

## Breaking changes / config
- **Notification settings removed.** Signals now calls notification-service with its Keycloak service client (`KEYCLOAK_API_CLIENT_ID` / `KEYCLOAK_API_CLIENT_SECRET`) and keeps `NOTIFICATION_SERVICE_ENDPOINT`. These settings are no longer read and can be removed: `NOTIFICATION_SERVICE_KEY_ID`, `NOTIFICATION_SERVICE_SECRET`, `SMS_TEMPLATE_ID`, `SMS_MESSAGES_PATH`, `EMAIL_MESSAGES_PATH`, `NOTIFICATION_FROM_EMAIL` and `NOTIFICATION_REPLY_TO`. Sender identity and message wording now live in notification-service. The per-network message catalogue is generated into Blue-Dots-Economy/bluedots-schemas. (#792)
- **Guardian phone backfill, once per environment after deploying.** Run the one-off guardian phone backfill tool (`signals-guardian-ref-backfill` in Blue-Dots-Economy/adhoc-scripts#37; dry run first, then with `--apply`). It needs the API's database connection and PII key, and a connection to the Signals database. It converts guardian phone numbers saved before this release to the international format, so each guardian's ward count includes wards linked before the change. The tool is not part of this release. (#792, #1028)
- **Guardian email is now checked as an email address** on the two guardian consent endpoints, and the API description says so. Before, any non-empty text was accepted. (#792)
- **`MAP_PROVIDER`** (new, server) picks the geocoder: `leaflet` (Photon), `google-maps` or `mappls`. The API refuses to start when the chosen provider has no key. Left unset, the old rule still applies for one release (Google when `GOOGLE_GEOCODING_API_KEY` is set, otherwise Photon), and a warning is logged. Set it explicitly. (#999)
- **`MAP_PROVIDER_API_KEY`** (new, server) replaces `GOOGLE_GEOCODING_API_KEY`. **`MAP_GEOCODER_URL`** (new, server) replaces `PHOTON_URL`. The old names still work for one release, with a warning. If neither URL is set on a `leaflet` deployment, the public Photon server is used and a warning is logged; it is not meant for production traffic. (#999)
- **`GEO_CREATE_DAILY_CAP`** (new, optional, server): the number of live address lookups per day (UTC) for item creation. Unset means no limit. `GEO_CACHE_TTL_SECONDS` and `GEO_CACHE_NEGATIVE_TTL_SECONDS` now accept `0`. (#999)
- **Browser map settings.** `VITE_MAP_PROVIDER` picks the map and address search; an unknown value shows no map and no search. `VITE_MAP_PROVIDER_API_KEY` replaces `VITE_GOOGLE_MAPS_API_KEY`. `VITE_MAP_SEARCH_URL` replaces `VITE_PHOTON_URL`. `VITE_MAP_TILES_URL` sets the OpenStreetMap tile server. Old names still work for one release. When the URLs are unset, the public servers are used with a console warning. (#1000, #1002)
- **Mappls needs two keys and an account change.** It needs a web application key in the browser (`VITE_MAP_PROVIDER_API_KEY`) and a cloud application key on the server (`MAP_PROVIDER_API_KEY`). Before deploying, ask Mappls to turn on coordinates for both: Place Details on the web application and Geocode on the cloud application. Without them, addresses get no point and the server logs a configuration error. The Mappls dark map stays light until Mappls enables its night style. (#999, #1000, #1002)
- Deployment values (Helm) for the map settings come through bluedots-automation. (#1002)

## What users will notice
- On deployments set up for MapmyIndia, the map, address suggestions and the "Powered by Mappls" line come from MapmyIndia.
- On OpenStreetMap deployments, "Get directions" on a desktop opens OpenStreetMap.
- Emails and text messages may read slightly differently, because notification-service now supplies the wording.
- New users get the welcome text message only when their phone number is verified.

## Deploy ordering
- Deploy notification-service with its notify endpoint (Blue-Dots-Economy/notification-service#147) and its message catalogue (Blue-Dots-Economy/bluedots-schemas) before this release, because Signals no longer sends messages itself. (#792)
- Apply the Keycloak and deployment changes in Blue-Dots-Economy/bluedots-automation#260 and the sign-in code change in Blue-Dots-Economy/keycloak-otp-authenticator#9 in the same rollout, so the Signals service client can call notification-service and sign-in codes keep arriving. (#792)
- After this release is live in an environment, run the one-off guardian phone backfill (`signals-guardian-ref-backfill` in the one-off scripts repo, Blue-Dots-Economy/adhoc-scripts#37) once there: dry run first, then `--apply`. Before it runs, guardians whose number was saved in the old format can link more wards than the limit allows. (#792, #1028)
- For a Mappls deployment, Mappls must enable coordinates on both keys before the Signals release with `MAP_PROVIDER=mappls` goes live. (#999)
