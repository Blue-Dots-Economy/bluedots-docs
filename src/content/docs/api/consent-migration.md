---
title: Moving from the old consent routes
description: Which consent and age routes were removed from the Signals API, and which request replaces each one.
sidebar:
  order: 12
---

The old consent routes are gone. Calls to them answer `404`. Use the replacements below.

## Replacement table

| Removed route | Use instead |
|---|---|
| `POST /consent/accept` | `POST /consent-records` with category `platform_terms` or `privacy` |
| `POST /consent/profile-accept` | `POST /consent-records` with category `profile_creation` and `item_id` |
| `GET /consent/status` | `GET /consent-records?latest=true`, or `GET /accounts/{id}` |
| `GET /consent/profile-status` | `GET /consent-records?item_id=…&latest=true` |
| `GET /consent/status-by-identifier` | Retired, no replacement |
| `POST /auth/u18-precheck` | Retired, no replacement |
| `POST /consent/u18/dob` | `PATCH /accounts/{id}` |
| `GET /consent/u18/status` | `GET /accounts/{id}`, fields `age_known` and `is_minor` |
| `POST /consent/u18/profile-consent/issue` and `/verify` | `POST /guardian-sign-offs` |
| `POST /consent/u18/profile-consent/precreate/issue` and `/precreate/verify` | `POST /guardian-sign-offs` |
| `POST /consent/u18/profile-consent/finalize` | `POST /guardian-sign-offs` |
| `POST /consent/u18/guardian` and `/guardian/verify` | `POST /guardian-sign-offs` |
| `POST /consent/u18/signup/guardian` and `/signup/guardian/verify` | `POST /auth/minor-signup/guardian` |
| `consentAttempt` query parameter on `GET /auth/session/login` | Ignored. Login still works. Send consent with `POST /consent-records` after sign-in |

All paths above start with `/api/v1`.

## What changes for your integration

- **Versions.** Every create now needs the version the person was shown. A stale version answers `409 consent_version_stale` with `current_version`.
- **One route for given and withdrawn.** Withdrawing is a new record with `decision: withdrawn`. Reading the state of a consent means reading its newest record.
- **One guardian route.** The issue, verify and finalise steps become one request sent twice. See [Guardian sign-off](/api/guardian-sign-off/).
- **Age.** Record a holder's age with `PATCH /accounts/{id}`. Read it from `GET /accounts/{id}`.
- **Retries.** Send `Idempotency-Key` on creates.

## Routes that did not change

The voice bot routes keep their request and response shapes: `/admin/participant` and `/action/perform`. Consent given inline on `POST /accounts`, `POST /items` and the action routes works as before, and is recorded in the same history.

## API reference

The generated Signals-DPG reference refreshes when the Signals release is merged and synced. Until then the removed routes can still appear in it. This change ships with Signals pull requests #1137, #1141 and #1142.

## Related pages

- [Consent records](/api/consent-records/)
- [Guardian sign-off](/api/guardian-sign-off/)
