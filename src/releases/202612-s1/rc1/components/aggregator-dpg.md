---
repo: "aggregator-dpg"
tag: "202612-s1-rc1"
commit: "7e44296b9b7715b18b9da3ba9db22d219a1da16e"
base: "develop"
previous_tag: "202611-s2-rc1"
cut_at: "2026-12-16"
release_url: "https://github.com/Blue-Dots-Economy/aggregator-dpg/releases/tag/202612-s1-rc1"
prs:
  - number: 1224
    title: "feat(api): #1225 let the network admin run voice and email campaigns"
    url: "https://github.com/Blue-Dots-Economy/aggregator-dpg/pull/1224"
  - number: 1254
    title: "promote: feature → develop (2026-12-15, sprint 202612-s1 close)"
    url: "https://github.com/Blue-Dots-Economy/aggregator-dpg/pull/1254"
  - number: 1256
    title: "promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)"
    url: "https://github.com/Blue-Dots-Economy/aggregator-dpg/pull/1256"
notes_missing: false
---
## Release Notes
**#1254 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
**Organisations**
- The network admin can set up its own team once from the console. The team works like any other organisation: the network admin invites coordinators into it and gets its own coordinator account there, so it can onboard participants itself. When the network admin changes, the team passes to the new admin. (#1234, #1235)
- The built-in Default organisation is removed, and every organisation now works the same way in the API and the console. The upgrade deletes it only when no coordinators or their work are left in it. Otherwise the upgrade stops and changes nothing. (#1242, #1243)
- Organisation responses no longer say whether an organisation is the Default one. They now say whether it is the network admin's team. (#1242, #1243)
- The organisation docs explain what to check and how to empty the Default organisation before an upgrade, and how organisations work without it. (#1244)

**Maps and location**
- On deployments that use Mappls (MapmyIndia) as their map provider, the address boxes on aggregator forms now search with Mappls too, so every location on the map comes from the same service. Deployments that use Google or Photon are unchanged. (#1233)

**Housekeeping**
- The local and test sign-in setup now includes the notification service, which the end-to-end notification tests need. Real clusters get this from the deployment repo. (#834)

**#1256 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
**Profile verification**
- Coordinators can verify a participant's profile. The record is signed in the name of the coordinator's organisation and stored in Signals. The portal stops if the profile changed after the screen opened, or if a required detail is empty (#1237).
- Every newly approved organisation gets its signing identity in the background. A failure there never blocks the approval (#1237).
- Coordinators get the permission to verify, and organisation onboarders no longer have it (#1237).
- Bulk uploads take a "details verified" confirmation, required or optional per participant type. Confirmed rows are marked verified, and the upload results count the rows that were verified, missing a detail, or not recorded (#1237, #1238).
- The participant list gets All / Needs Review / Verified tabs and a Verify button. The Verify popup shows details under "Required for verification" and "Optional", marks empty, changed and new details, and works on phones. Text is in English, Hindi and Kannada (#1240).
- The bulk-upload checkbox wording, the deployment settings, an operator guide, and an optional local signing service for development (#1241).

## In Plain Terms
**#1224 feat(api): #1225 let the network admin run voice and email campaigns**
Only coordinators could start call or email campaigns, and only for their own people. Now the network admin can start them for anyone in the network. Downloading personal details stays off for the network admin.

**#1254 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
The network admin can now set up its own team and do the hands-on work of a coordinator, such as uploading participant lists and sharing registration links. The old built-in "Default" organisation is gone, so every organisation behaves the same way. On deployments that use MapmyIndia maps, address search on forms uses MapmyIndia too.

**#1256 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
Coordinators can now mark a participant's profile as checked, one at a time or for a whole upload file. They can see which profiles need checking and which details changed since the last check. Each check is signed for the coordinator's organisation, so it can be confirmed later. Nothing appears until verification is switched on for that kind of participant.

## Breaking changes / config
**#1254 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
- **Default organisation removal (database migration 0041).** The migration deletes the Default organisation, and only when nothing uses it. If coordinators, their work or child organisations are still in it, the migration stops with a count per table, changes nothing, and the API does not start. Move them out first with the coordinator organisation move script (Blue-Dots-Economy/adhoc-scripts#32), then deploy. Check who owns the Default organisation before you deploy; the organisation docs give a read-only check. Take a database snapshot first: rolling back after the upgrade needs it. (#1242, #1244)
- **Default organisation login group.** On its first start after the upgrade, the API deletes the Default organisation's group in the login server (Keycloak), once. (#1242)
- **Old instances.** The instance upgrade tool now refuses instances whose coordinators have no organisation. Those instances upgrade in two steps; the instance upgrade runbook gives the fix. (#1242, #1244)
- **`DEFAULT_ORG_OWNER_EMAIL` removed.** The setting no longer exists. A value that is still set is ignored. (#1242, #1244)
- **API field renamed.** Organisation responses replace `is_default` with `is_network_admin_org`. Clients that read `is_default` must change. (#1242, #1243)
- **New API route.** `POST /v1/org/home/setup` sets up the network admin's team. There are no database changes, new roles or new settings for this feature. (#1234)
- **Map provider settings (web).** `MAP_PROVIDER` picks the address search provider: `leaflet` (Photon), `google-maps` or `mappls`. When it is blank, the web app uses Google if `GOOGLE_MAPS_API_KEY` is set, and Photon otherwise. Set it to match the Signals deployment's map provider. With `mappls`, also set `MAPPLS_WEB_KEY`, the browser key. It reaches the browser by design, so restrict it to the deployment's domain in the Mappls console. `MAPPLS_SEARCH_TIMEOUT_MS` is optional; blank means 8000 ms. (#1233)

**#1256 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
- **Database migrations `0042` to `0045`.** `0042` gives coordinators the verify permission. `0043` adds the upload confirmation and counters to bulk uploads. `0044` adds an index. `0045` removes the verify permission from organisation onboarders. All are additive or idempotent (#1237).
- **New settings `CREDENTIAL_SERVICE`, `SUNBIRD_RC_URL` and `SUNBIRD_RC_DID_HOST`** (API and worker). These are needed only when a participant type's verification settings turn verification on. `SUNBIRD_RC_DID_HOST` must match the value Signals uses (#1237, #1241).
- **New tuning settings with defaults:** `SUNBIRD_RC_TIMEOUT_MS` (5000), `VERIFY_ATTEMPTS` (2), `VERIFY_RETRY_DELAY_MS` (300), `BULK_VERIFY_ATTEMPTS` (3), `BULK_VERIFY_RETRY_BASE_MS` (1000) (#1237, #1238).
- **Consent text.** The bulk-upload confirmation is written to the consent log only once the deployment's consent text includes the verification statement. That statement comes from bluedots-schemas (#1237).
- **New APIs `GET /v1/participants/{itemId}/verification` and `POST /v1/participants/{itemId}/verify`.** `/v1/aggregator-config` now also returns verification settings and field labels per participant type. No routes were removed (#1237).

## What users will notice
**#1254 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
- The network admin sees a "Set up my team" page in the console until its team exists. After setup, "My Team" lists the network admin's own account, and "Onboard participants" appears in the menu.
- The network admin can invite coordinators into its own team, and they appear in "My Team" once they join.
- After a change of network admin, the new admin can add itself to the team from "My Team".
- The console no longer shows a Default organisation. In the organisations list, no organisation is pinned to the bottom, and every organisation counts in the totals.
- On deployments that use Mappls, address suggestions come from Mappls, with "Powered by Mappls" under the list.

**#1256 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
- Nothing, until verification is switched on for a participant type.
- Once it is on: the participant list gets All / Needs Review / Verified tabs, a Verification column and a Verify button.
- The Verify popup groups details under "Required for verification" and "Optional", and marks Changed and new details.
- Bulk upload shows a "details verified" checkbox, and Recent uploads shows how many rows were verified.
- Organisation onboarders no longer have the verify action. Coordinators do.

## Deploy ordering
**#1254 promote: feature → develop (2026-12-15, sprint 202612-s1 close)**
- Merge Blue-Dots-Economy/adhoc-scripts#32 and empty each instance's Default organisation with it before you deploy this API. Otherwise migration 0041 stops the API from starting. (#1242)
- Deploy the API and web images together. The previous console expects the old Default organisation field, which the API no longer sends, so the console can show errors while old web pods are replaced. (#1242, #1243)
- To use Mappls on an instance, deploy the bluedots-automation map provider settings (Blue-Dots-Economy/bluedots-automation#364) and the Signals Mappls support (Blue-Dots-Economy/signals-dpg#999, Blue-Dots-Economy/signals-dpg#1000) with this release, and set the same map provider for Signals and the aggregator. (#1233)

**#1256 promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)**
- Signals (Blue-Dots-Economy/signals-dpg#1008 to #1010) comes first, because the portal sends each verification to the new Signals attach API.
- The bluedots-schemas verification settings and consent text (Blue-Dots-Economy/bluedots-schemas#64) come before verification is switched on.
- The identity service and its settings (Blue-Dots-Economy/bluedots-automation#406, #407) come before verification is switched on.
- After the identity service is set up, run the adhoc scripts that create signing identities for existing organisations and flag newly added verification fields (Blue-Dots-Economy/adhoc-scripts#35, #36).
