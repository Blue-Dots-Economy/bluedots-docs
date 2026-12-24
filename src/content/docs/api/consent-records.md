---
title: Consent records
description: How to record, read and withdraw consent through the Signals API, what a consent record contains, and how versions and retries work.
sidebar:
  order: 10
---

A consent record says who agreed to what, when, and which version of the text they saw. You create one with `POST /api/v1/consent-records` and read them with `GET /api/v1/consent-records`. Records are never changed or deleted. A withdrawal is a new record.

This page is for developers building a sign-up form, a voice bot or an integration. The generated [Signals-DPG API reference](/api/) lists every field.

## What a consent record is

Each record is one row in a history that only grows. Signals writes a new row for every decision and never edits an old one.

- **What was agreed.** The `category` is one of `platform_terms`, `privacy`, `profile_creation` or `action`.
- **Which text.** The record stores the document `version`, not the words. The words come from the network's consent configuration.
- **Who and how.** The record names the actor, the `channel` (`self`, `link`, `bulk` or `voice`), whether the person or their guardian gave it (`given_by`), and the organisation that acted for them, if any.
- **Given or withdrawn.** The `decision` is `given` or `withdrawn`.

The current state of a consent is its newest record. A consent counts as held when the newest record is `given`. The field `is_current` is true when that newest record is `given` and carries the current document version.

| Category | Applies to | Extra fields |
|---|---|---|
| `platform_terms` | The account, on one network and brand | none |
| `privacy` | The account, on one network and brand | none |
| `profile_creation` | One profile | `item_id` |
| `action` | One action between profiles | `item_id`, `action_type`, `stage`, and `action_id` at the accept stage |

Profile consent needs the account's terms and privacy consent first.

## Versions and brands

Each network has its own consent documents, and a brand can override them. A document has a version number that goes up when the text changes.

The caller sends the version the person was shown. Signals accepts it only when it is the current one. If the text has changed since, the answer is `409` with the version to show instead:

```json
{
  "code": "consent_version_stale",
  "detail": "…",
  "current_version": 3
}
```

Fetch the new text, show it, and send the request again with `current_version`. Never fill in the version for the person.

## Error codes

Problem bodies carry a lowercase `code`, such as `consent_version_stale`. Older clients may also read the upper-case `error` field with the same name, such as `CONSENT_VERSION_STALE`. Both are sent. New code should read `code`.

## Record a consent

Send one object, or an array of up to 100.

```http
POST /api/v1/consent-records
Idempotency-Key: 6f2c1b3e-…

{
  "network": "blue_dot",
  "category": "platform_terms",
  "decision": "given",
  "version": 3
}
```

- **Signed-in person.** They record for their own account. The channel is always `self`.
- **Organisation caller.** Send `account_id`. You can record only for accounts and profiles in your custody, and you cannot withdraw platform terms or privacy for a person. You can withdraw `profile_creation` consent for a profile in your custody. A minor's profile is refused with `u18_not_allowed`.
- **One record.** The answer is `201` with a `Location` header and the record.
- **A batch.** The answer is `200` with a `results` entry for each item and a `summary`.
- **Already current.** If the same consent is already held at this version, the answer is `200` with the held record and nothing new is written.

Giving profile consent moves a draft profile to live. If a profile limit holds it back, the answer carries a `message` that says why.

## Read consent

```http
GET /api/v1/consent-records?account_id=…&latest=true
```

- A signed-in person reads their own account. An organisation names `account_id` and sees the account consent it reaches and the profile records in its custody.
- `latest=true` returns only the newest record for each consent. That is the state to show on screen.
- Filters: `item_id`, `action_id`, `network`, `category` (comma-separated), `given_by`.
- Results are newest first. Page with `limit` and `cursor`; pass the `next_cursor` of the last page as `cursor`.
- `GET /api/v1/consent-records/{consent_record_id}` returns one record. Its ETag is the record id, because a record never changes.

Account reads also show consent state, and the profile reads show whether profile consent is held.

## Withdraw a consent

Send the same request with `"decision": "withdrawn"`. A withdrawal withdraws the version the person holds, so you do not send `version`. If nothing is held the answer is `404 consent_record_not_found`.

- **Profile consent.** A live profile pauses. Signals publishes the pause event after the change is saved.
- **Platform terms or privacy.** While the newest record for either is `withdrawn`, the account cannot create or edit profiles, start actions or respond to them. Those requests answer `422 consent_required`. This includes an organisation acting for the account. The holder gives consent again to lift it.
- **Action consent** cannot be withdrawn.
- **Organisations** cannot withdraw platform terms or privacy for a person (`422 consent_not_withdrawable`). An organisation with custody of a profile can withdraw its `profile_creation` consent, which pauses the profile.

## Retrying safely

Send an `Idempotency-Key` header on `POST /api/v1/consent-records` and `POST /api/v1/guardian-sign-offs`. Repeating the same key and body within 24 hours returns the first response and writes nothing new. A batch is saved as a whole, so a retry never leaves half of it written.

## Voice bot routes

The voice bot routes keep the same request and response shapes: `POST` and `GET /api/v1/admin/participant`, and `POST /api/v1/action/perform`. They write to the same history. On `/admin/participant`, a `compliance` entry with `channel: voice` records the person's consent. After a version bump the next call records it again, so a returning caller is asked once for the new text.

If the holder has withdrawn terms or privacy, an organisation writing to that account through `/admin/participant` gets `422 consent_required`. A voice call from the holder can give consent again.

## Related pages

- [Guardian sign-off for a minor's profile](/api/guardian-sign-off/)
- [Moving from the old consent routes](/api/consent-migration/)
- [API Conventions](/api/conventions/)
