---
repo: "signals-dpg"
tag: "202611-s2-rc1"
commit: "f23153264d89a244bd9d77d48ffc18b840428497"
base: "develop"
previous_tag: "202611-s1-rc2"
cut_at: "2026-12-15"
release_url: "https://github.com/Blue-Dots-Economy/signals-dpg/releases/tag/202611-s2-rc1"
prs:
  - number: 985
    title: "promote: feature → develop (2026-11-27 cycle)"
    url: "https://github.com/Blue-Dots-Economy/signals-dpg/pull/985"
notes_missing: false
---
## Release Notes
**Profiles**
- An account can have a set number of visible (live) profiles and a set total, configured per domain in `network.json` as `profile_limits: { live, total }`. A profile that would go live at the live limit is saved as a draft and the response says why. A create at the total limit is refused with `409 PROFILE_LIMIT_REACHED`. (#969)
- The sidebar lists every own profile, not just the first 100. The screen says plainly when a profile was kept as a draft by the limit, and shows the limit errors on create and resume. (#970)

**Phone numbers**
- Phones are checked by each country's rules. `PHONE_COUNTRIES` lists the accepted countries (blank = India only). Sign-in and sign-up accept mobiles from any listed country and refuse landlines before sending a code. The invalid-phone message no longer names India. (#959, #960)
- The example network schemas (blue_dot, orange_dot, purple_dot, yellow_dot) expect phones as `+<code><number>`. (#961, #965)

**Sign-in**
- Aggregator accounts are recognised by the new user id claim. No visible change. (#958, #962)

**Housekeeping**
- 44 intentional fire-and-forget calls in the UI are marked so the code-quality check passes; no behaviour change. (#968, #984)
- `qs` and `follow-redirects` overrides raised for security alerts. (#982)
- TypeScript and React rules for contributors. (#891)

## In Plain Terms
None.

## Breaking changes / config
- **Partner API (`GET /admin/participant`):** new optional `lifecycle_status` filter (`draft`, `live`, `paused`) and `limit` (1–1000, newest N items). Omitted returns every item as before. Write responses may carry a top-level `message` when a profile is kept as a draft. (#969)
- **Network config:** `max_profiles_per_user` is removed and ignored; set `profile_limits` per domain instead (bluedots-schemas #58). A domain without it behaves as today. (#969)
- **`PHONE_COUNTRIES`** (default India). A bad value stops the API from starting. Set through bluedots-automation #344 (`_phone_countries`). (#959)
- **Stored phones:** before loading the stricter schemas on an instance, convert existing numbers with the `phone-normalise` scripts in adhoc-scripts (branch `feat/955-phone-normalise`). Signals validates the whole profile on every save, so a profile still holding `9876543210` fails its next edit. (#965)
- No database migrations.

## What users will notice
- People with many profiles see all of them in the sidebar, and are told when a profile stayed a draft because the account is at its limit.
- Sign-in accepts mobiles from every country the deployment lists.

## Deploy ordering
- Run `phone-normalise` on each instance, then load the stricter network schemas, then deploy aggregator-dpg #1201/#1202 (they send `+` phones).
- bluedots-schemas #58 (`profile_limits`) together with this release.
- The user id changes ship in the aggregator #1084/#1085 maintenance window (see the aggregator promotion PR).
