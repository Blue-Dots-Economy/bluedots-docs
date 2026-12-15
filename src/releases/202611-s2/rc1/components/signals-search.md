---
repo: "signals-search"
tag: "202611-s2-rc1"
commit: "ec332362a2afe880a5e67ed44ad84c6e0264a578"
base: "develop"
previous_tag: "202610-s1-rc2"
cut_at: "2026-12-15"
release_url: "https://github.com/Blue-Dots-Economy/signals-search/releases/tag/202611-s2-rc1"
prs:
  - number: 221
    title: "promote: feature → develop (2026-11-13 cycle)"
    url: "https://github.com/Blue-Dots-Economy/signals-search/pull/221"
  - number: 227
    title: "promote: feature → develop (2026-11-27 cycle)"
    url: "https://github.com/Blue-Dots-Economy/signals-search/pull/227"
notes_missing: false
---
## Release Notes
**#221 promote: feature → develop (2026-11-13 cycle)**
- Search accepts a text address (place name or pincode) in `spatial[0].address` and returns the resolved place in `resolvedLocation`. (#218)
- An API key's owner falls back to `reference_id`, as Signals-DPG does. (#217)
- Dependency updates: fastify 5.12.8 and @scalar/fastify-api-reference 1.77. GitHub Actions updated. (#219, #220)

**#227 promote: feature → develop (2026-11-27 cycle)**
- Search can filter results by the profile's latest action: type, status, status group and action dates. (#225)
- Search can return the profile's latest action with each result. (#225)
- Search can filter results by created date and updated date. (#225)
- `undici` 8.x overridden to 8.12.2 or later (test-only dependency). (#226)

## In Plain Terms
None.

## Breaking changes / config
**#221 promote: feature → develop (2026-11-13 cycle)**
- Text-address search calls the Signals-DPG geocode endpoint with a Keycloak service token from `signals-search-client`. bluedots-automation #319 provisions the client and config. (#218)
- No schema changes.

**#227 promote: feature → develop (2026-11-27 cycle)**
None. All new search options are optional and off by default.

## What users will notice
**#221 promote: feature → develop (2026-11-13 cycle)**
Search callers can send a place name or pincode instead of coordinates.

**#227 promote: feature → develop (2026-11-27 cycle)**
Nothing until a caller uses the new filters.

## Deploy ordering
**#221 promote: feature → develop (2026-11-13 cycle)**
1. bluedots-automation #319 (Keycloak client and geocode config).
2. signals-dpg #914 (geocode endpoint).
3. This service.
