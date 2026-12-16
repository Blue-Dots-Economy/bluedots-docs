---
repo: "signals-search"
tag: "202612-s1-rc1"
commit: "a4ff2ffaf7a93a009891ad2e8d0f79780c677bb3"
base: "develop"
previous_tag: "202611-s2-rc1"
cut_at: "2026-12-16"
release_url: "https://github.com/Blue-Dots-Economy/signals-search/releases/tag/202612-s1-rc1"
prs:
  - number: 241
    title: "promote: feature → develop (2026-12-16, sprint 202612-s1 close, profile verification)"
    url: "https://github.com/Blue-Dots-Economy/signals-search/pull/241"
notes_missing: false
---
## Release Notes
**Search and discovery**
- A search request can now ask for verified profiles only. Leaving the flag out, or setting it to false, returns the same results as before (#239).
- Every search result now says whether the profile is verified or pending (#239).
- Results cached before this change are not reused, so the first searches after deploy run fresh (#239).

## In Plain Terms
Search can now return only the profiles a coordinator has verified, when the caller asks for that. Every result says whether the profile is verified or still pending. Searches that don't ask get the same results as before.

## Breaking changes / config
- **`POST /v1/search` gains an optional `verified` flag in the request, and each result gains `verification_status` (`pending` or `verified`).** Both are additive, and no fields were removed (#239).
- **The result cache key changed**, so earlier cached entries are ignored. No action needed (#239).

## What users will notice
None.

## Deploy ordering
- Deploy after Signals (Blue-Dots-Economy/signals-dpg#1008), which adds the verification status column to the shared database. Deployed earlier, every search fails.
