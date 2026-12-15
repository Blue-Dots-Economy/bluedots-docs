---
repo: "aggregator-dpg"
tag: "202611-s2-rc1"
commit: "f1546231b999e993d1c26ae31b61ff1981867637"
base: "develop"
previous_tag: "202611-s1-rc4"
cut_at: "2026-12-15"
release_url: "https://github.com/Blue-Dots-Economy/aggregator-dpg/releases/tag/202611-s2-rc1"
prs:
  - number: 1213
    title: "promote: feature → develop (2026-11-27 cycle)"
    url: "https://github.com/Blue-Dots-Economy/aggregator-dpg/pull/1213"
notes_missing: false
---
## Release Notes
**Coordinator id**
- Coordinators are identified by a user id instead of the aggregator id, in the database, sign-in tokens, bulk jobs and API responses. No visible change for users. (#1166, #1167, #1173, #1174, #1189–#1191, #1193–#1198)
- The invite accept, profile and onboarding responses name the coordinator id `user_id` instead of `aggregator_id`. (#1197, #1198)
- New one-off instance-upgrade steps: copy the user id onto existing coordinators, then remove the old aggregator id. (#1166, #1193)

**Phone numbers**
- Phones are checked by each country's rules, with `PHONE_COUNTRIES` listing the accepted countries (blank = India only). Numbers typed with spaces, dashes or brackets are accepted and stored as `+<code><number>`. (#1183, #1186)
- Bulk rows with spaced or dashed phones now upload. Networks that store bare 10-digit numbers take only numbers from the first country. (#1184)
- The phone box offers the deployment's countries. A bad `PHONE_COUNTRIES` no longer takes the portal down: the forms offer India only and an error is logged. (#1185)
- Voice-bot numbers may be landlines, from any country. (#1183)
- The Signals profile, single and bulk, now gets the cleaned `+<code><number>` phone. (#1201, #1202)

**Housekeeping**
- `next` 15.5.29 for three Next.js advisories; decorative SVGs marked `aria-hidden`. (#1209)
- PR smoke builds no longer write the Docker build cache. (#1104)

## In Plain Terms
None.

## Breaking changes / config
- **Maintenance window required (#1084/#1085/#1188).** Existing coordinators cannot sign in until the copy step has run. Order: deploy Keycloak and the aggregator, run the copy step (dry run first, until it reports nothing left), test sign-in, snapshot the Keycloak database, run the remove step, deploy Keycloak once more. After the remove step, rolling back needs the snapshot. bluedots-automation #351 and the rollout guide (#352) describe it.
- **Sign-in tokens whose two id claims disagree are refused** (#1173). The copy step must report no conflicts first.
- **Bulk uploads:** let running bulk uploads finish before deploying; a job queued by the previous release can't be read. (#1194)
- **API responses:** the five responses above rename `aggregator_id` to `user_id`. The only reader is the portal, shipped together. Regenerate the bluedots-e2e API client. (#1197)
- **Log search:** the refused sign-in log entry is renamed. (#1195)
- **`PHONE_COUNTRIES`** (default India). A bad value stops the API and worker from starting. Set through bluedots-automation #344.
- **Signals schemas first:** deploy #1201/#1202 only after the stricter network schemas are live on the instance (signals-dpg #965). Until then orange_dot, purple_dot and yellow_dot refuse a `+` number.
- No database migrations.

## What users will notice
- Phone boxes offer the deployment's countries and accept numbers typed with spaces or dashes.
- Nothing changes for coordinators once the copy step has run on their instance.

## Deploy ordering
1. bluedots-automation #343, #344, then the aggregator and Signals releases.
2. Inside the maintenance window: #351 Keycloak + aggregator, copy, test, snapshot, remove, Keycloak again.
3. signals-dpg `phone-normalise` and the stricter schemas before #1201/#1202.
