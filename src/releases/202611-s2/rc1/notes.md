---
tag: '202611-s2-rc1'
---

## Summary

Phone numbers are checked by each country's rules, accounts have a set limit on profiles, coordinators get a new user id, and search can find places by name or pincode.

aggregator-dpg, notification-service, signals-dpg and signals-search cut this tag. Every repo carried notes; notification-service has only security updates.

## Release Notes

**Phone numbers**
- Phones are checked by each country's rules. `PHONE_COUNTRIES` lists the accepted countries (blank = India only). Numbers typed with spaces, dashes or brackets are accepted and stored as `+<code><number>`. (Blue-Dots-Economy/signals-dpg#959, Blue-Dots-Economy/signals-dpg#960, Blue-Dots-Economy/aggregator-dpg#1183, Blue-Dots-Economy/aggregator-dpg#1186)
- Sign-in and sign-up accept mobiles from any listed country and refuse landlines before sending a code. The invalid-phone message no longer names India. (Blue-Dots-Economy/signals-dpg#959, Blue-Dots-Economy/signals-dpg#960)
- The example network schemas (blue_dot, orange_dot, purple_dot, yellow_dot) expect phones as `+<code><number>`. (Blue-Dots-Economy/signals-dpg#961, Blue-Dots-Economy/signals-dpg#965)
- The aggregator portal's phone box offers the deployment's countries. A bad `PHONE_COUNTRIES` no longer takes the portal down: the forms offer India only and an error is logged. (Blue-Dots-Economy/aggregator-dpg#1185)
- Bulk rows with spaced or dashed phones now upload. Networks that store bare 10-digit numbers take only numbers from the first country. (Blue-Dots-Economy/aggregator-dpg#1184)
- Voice-bot numbers may be landlines, from any country. (Blue-Dots-Economy/aggregator-dpg#1183)
- The aggregator sends the cleaned `+<code><number>` phone to the Signals profile, for single and bulk registration. (Blue-Dots-Economy/aggregator-dpg#1201, Blue-Dots-Economy/aggregator-dpg#1202)

**Profiles**
- An account can have a set number of live profiles and a set total, configured per domain in `network.json` as `profile_limits: { live, total }`. A profile that would go live at the live limit is saved as a draft and the response says why; a create at the total limit is refused with `409 PROFILE_LIMIT_REACHED`. (Blue-Dots-Economy/signals-dpg#969)
- The sidebar lists every profile the account owns; it used to stop at 100. The screen says plainly when the limit kept a profile as a draft, and shows the limit errors on create and resume. (Blue-Dots-Economy/signals-dpg#970)

**Coordinator id**
- Coordinators are identified by a user id instead of the aggregator id, in the database, sign-in, bulk jobs and API responses. Signals-DPG recognises aggregator accounts by the new id. No visible change for users. (Blue-Dots-Economy/aggregator-dpg#1166, Blue-Dots-Economy/aggregator-dpg#1167, Blue-Dots-Economy/aggregator-dpg#1173, Blue-Dots-Economy/aggregator-dpg#1174, Blue-Dots-Economy/aggregator-dpg#1189, Blue-Dots-Economy/aggregator-dpg#1190, Blue-Dots-Economy/aggregator-dpg#1191, Blue-Dots-Economy/aggregator-dpg#1193, Blue-Dots-Economy/aggregator-dpg#1194, Blue-Dots-Economy/aggregator-dpg#1195, Blue-Dots-Economy/aggregator-dpg#1196, Blue-Dots-Economy/signals-dpg#958, Blue-Dots-Economy/signals-dpg#962)
- The invite accept, profile and onboarding responses name the coordinator id `user_id` instead of `aggregator_id`. (Blue-Dots-Economy/aggregator-dpg#1197, Blue-Dots-Economy/aggregator-dpg#1198)
- New one-off instance-upgrade steps: copy the user id onto existing coordinators, then remove the old aggregator id. (Blue-Dots-Economy/aggregator-dpg#1166, Blue-Dots-Economy/aggregator-dpg#1193)

**Search**
- Search accepts a text address (place name or pincode) in `spatial[0].address` and returns the resolved place in `resolvedLocation`. (Blue-Dots-Economy/signals-search#218)
- Search can filter results by the profile's latest action (type, status, status group and action dates) and can return that action with each result. (Blue-Dots-Economy/signals-search#225)
- Search can filter results by created date and updated date. (Blue-Dots-Economy/signals-search#225)
- An API key's owner falls back to `reference_id`, as Signals-DPG does. (Blue-Dots-Economy/signals-search#217)

**Housekeeping**
- Dependency updates for security alerts: `next` 15.5.29 in aggregator-dpg, `nodemailer` and `zod` in notification-service, `qs` and `follow-redirects` in signals-dpg, `undici` (test-only) in signals-search. (Blue-Dots-Economy/aggregator-dpg#1209, Blue-Dots-Economy/notification-service#204, Blue-Dots-Economy/signals-dpg#982, Blue-Dots-Economy/signals-search#226)
- Other dependency updates in signals-search: fastify 5.12.8, @scalar/fastify-api-reference 1.77 and GitHub Actions. (Blue-Dots-Economy/signals-search#219, Blue-Dots-Economy/signals-search#220)
- Decorative images in the aggregator portal are hidden from screen readers. (Blue-Dots-Economy/aggregator-dpg#1209)
- 44 intentional fire-and-forget calls in the Signals UI are marked so the code-quality check passes; no behaviour change. (Blue-Dots-Economy/signals-dpg#968, Blue-Dots-Economy/signals-dpg#984)
- PR smoke builds no longer write the Docker build cache, and contributors have TypeScript and React rules. (Blue-Dots-Economy/aggregator-dpg#1104, Blue-Dots-Economy/signals-dpg#891)

## In Plain Terms

People can now sign in and register with a mobile number from any country the deployment allows, typed with spaces or dashes. Each account can keep only a set number of profiles visible, and anyone at the limit is told why a profile stayed a draft. Search can find places by name or pincode and filter by recent activity. Coordinators move to a new kind of account id, which needs a short planned break in service.

## Breaking changes / config

- **Maintenance window for the coordinator id.** Existing coordinators cannot sign in until the copy step has run. Order: deploy Keycloak and aggregator-dpg, run the copy step (dry run first, until it reports nothing left), test sign-in, take a snapshot of the Keycloak database, run the remove step, deploy Keycloak once more. After the remove step, rolling back needs the snapshot. (Blue-Dots-Economy/aggregator-dpg#1084, Blue-Dots-Economy/aggregator-dpg#1085, Blue-Dots-Economy/aggregator-dpg#1188, Blue-Dots-Economy/bluedots-automation#351, Blue-Dots-Economy/bluedots-automation#352)
- **Coordinators whose old and new ids disagree cannot sign in.** The copy step must report no conflicts before the deploy. (Blue-Dots-Economy/aggregator-dpg#1173)
- **Bulk uploads in aggregator-dpg:** let running bulk uploads finish before deploying. The new release cannot read a job queued by the previous one. (Blue-Dots-Economy/aggregator-dpg#1194)
- **aggregator-dpg API responses:** the invite accept, profile and onboarding responses rename `aggregator_id` to `user_id`. The only reader is the portal, which ships with it. Regenerate the bluedots-e2e API client. (Blue-Dots-Economy/aggregator-dpg#1197)
- **Log search:** the log entry for a refused coordinator sign-in has a new name. (Blue-Dots-Economy/aggregator-dpg#1195)
- **`PHONE_COUNTRIES`**, read by aggregator-dpg and signals-dpg. Default India. A bad value stops the aggregator API, the aggregator worker and the Signals API from starting. Set it through bluedots-automation (`_phone_countries`). (Blue-Dots-Economy/bluedots-automation#344, Blue-Dots-Economy/signals-dpg#959, Blue-Dots-Economy/aggregator-dpg#1183)
- **Stored phones in signals-dpg:** before loading the stricter network schemas on an instance, convert existing numbers to `+<code><number>` with the phone conversion scripts. Signals checks the whole profile on every save, so a profile still holding `9876543210` fails its next edit. (Blue-Dots-Economy/signals-dpg#965)
- **Phones sent by aggregator-dpg:** until the stricter schemas are live, orange_dot, purple_dot and yellow_dot refuse a number that starts with `+`. (Blue-Dots-Economy/aggregator-dpg#1201, Blue-Dots-Economy/aggregator-dpg#1202)
- **Network config:** `max_profiles_per_user` is removed and ignored. Set `profile_limits` per domain instead. A domain without it behaves as before. (Blue-Dots-Economy/signals-dpg#969, Blue-Dots-Economy/bluedots-schemas#58)
- **Partner API (`GET /admin/participant`) in signals-dpg:** new optional `lifecycle_status` filter (`draft`, `live`, `paused`) and `limit` (1 to 1000, newest first). Leaving them out returns every item as before. Write responses may carry a top-level `message` when a profile is kept as a draft. (Blue-Dots-Economy/signals-dpg#969)
- **Text-address search:** signals-search calls the Signals-DPG geocode endpoint with a Keycloak service account, `signals-search-client`. bluedots-automation provisions the client and its settings. (Blue-Dots-Economy/signals-search#218, Blue-Dots-Economy/bluedots-automation#319)
- No database migrations in any repo.

## What users will notice

- Phone boxes in the aggregator portal offer the deployment's countries and accept numbers typed with spaces or dashes.
- Sign-in accepts mobiles from every country the deployment lists, and the invalid-phone message no longer names India.
- People with many profiles see all of them in the sidebar, and are told when a profile stayed a draft because the account is at its limit.
- Nothing changes for coordinators once the copy step has run on their instance.

## Deploy ordering

- Deploy bluedots-automation (Blue-Dots-Economy/bluedots-automation#343, Blue-Dots-Economy/bluedots-automation#344) before aggregator-dpg and signals-dpg, because it sets `PHONE_COUNTRIES` for both.
- Deploy bluedots-schemas `profile_limits` (Blue-Dots-Economy/bluedots-schemas#58) together with signals-dpg (Blue-Dots-Economy/signals-dpg#969), because `max_profiles_per_user` is no longer read.
- On each instance, convert stored phones, then load the stricter network schemas (Blue-Dots-Economy/signals-dpg#965), then deploy aggregator-dpg (Blue-Dots-Economy/aggregator-dpg#1201, Blue-Dots-Economy/aggregator-dpg#1202), because the aggregator sends phones in `+<code><number>` form.
- Deploy aggregator-dpg and Keycloak in the coordinator id maintenance window (Blue-Dots-Economy/bluedots-automation#351), with the signals-dpg sign-in change (Blue-Dots-Economy/signals-dpg#958, Blue-Dots-Economy/signals-dpg#962) in the same window, because both read the new user id.
- Deploy bluedots-automation (Blue-Dots-Economy/bluedots-automation#319), then the signals-dpg geocode endpoint (Blue-Dots-Economy/signals-dpg#914), then signals-search (Blue-Dots-Economy/signals-search#218), because text-address search needs both the service account and the endpoint.
