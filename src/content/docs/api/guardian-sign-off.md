---
title: Guardian sign-off
description: How a guardian signs off a minor's profile with one request and a one-time code, so the profile goes from draft to live.
sidebar:
  order: 11
---

A minor's profile stays a draft until a guardian signs it off. The guardian does it with `POST /api/v1/guardian-sign-offs`, sent twice: once to get a code, and once more with the code. The guardian must be signed in and must own the profile.

## The two steps

1. **Send the sign-off.** Include the profile, the network and the statements the guardian saw. Without a code the answer is `428 guardian_otp_required`. Signals sends a one-time code to the guardian's verified contact. The answer carries `sent_to`, a masked version of that contact, for example `***1234`.
2. **Send the same body with the code.** Add the header `X-Guardian-OTP: <code>`. Signals writes the records and the profile goes live.

```http
POST /api/v1/guardian-sign-offs
Idempotency-Key: 0b9d7a52-…
X-Guardian-OTP: 482913

{
  "item_id": "<the minor's profile id>",
  "network": "blue_dot",
  "statements": [
    { "category": "profile_creation", "version": 2 }
  ]
}
```

Each statement is `profile_creation` or `action`. An `action` statement also names `action_type`, `stage` and, at the accept stage, `action_id`. Every statement carries the `version` the guardian was shown.

## What Signals checks first

Signals checks everything before it sends a code, so a guardian never receives a code for a request that would fail.

- The profile belongs to a minor and the signed-in account owns it.
- The guardian account is allowed to act as a guardian. A guardian known to be a minor is refused with `guardian_not_eligible`.
- Every version is the current one. Otherwise the answer is `409 consent_version_stale` with `current_version`.
- Every action named in a statement exists and matches.

The code works for one request body. It cannot be reused for a different request or by a different account.

## What gets recorded

The answer is `201` with `item_id` and `records`, every record written in order.

- A guardian declaration, and the platform terms and privacy documents.
- An adult declaration, when the guardian's age was not known. Signals records it in the same step.
- One record for each statement.

All of them show `given_by: guardian`, and the actor is the guardian's account. They are saved together or not at all. Giving `profile_creation` makes the profile live. If a profile limit stops that, the answer includes a `message` that says why.

## Organisations and children

- An organisation or service caller cannot sign off for a minor. It gets `u18_not_allowed`.
- In a minor's own signed-in session, the sign-off uses the session's guardian code. The guardian is asked for it once.

## Related pages

- [Consent records](/api/consent-records/)
- [Moving from the old consent routes](/api/consent-migration/)
