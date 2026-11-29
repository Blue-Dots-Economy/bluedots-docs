---
title: Testing & Quality
description: How to test the voice agents before and after every change, using the published test cases, the smoke tests, and the checks to make on every test call.
---

Quality is checked by people, with no special tools needed. Each agent has a published set of test cases. Every row says what the tester should say and what the agent must do. Copy the file into a spreadsheet and add columns for the actual response, the verdict and notes.

| Agent | Test cases | Count |
|---|---|---|
| Kaam Ki Baat | [KKB Inbound and Slim.csv](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/Test%20Cases/KKB%20Inbound%20and%20Slim.csv) | 60 cases: 10 smoke, 42 manual, 8 stress; 32 at P0 |
| Dhandhe Ki Baat | [DKB.csv](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/Test%20Cases/DKB.csv) | 50 cases: 10 smoke, 31 manual, 9 stress; 26 at P0 |

The [test cases README](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/Test%20Cases/README.md) explains how to read them. Some DKB opening lines were written before the agent took both inbound and outbound calls. Where a case and the prompt disagree, the prompt is correct.

## Priorities

| Priority | Meaning |
|---|---|
| P0 | Breaks the call or misleads the caller: an invented or wrong job, "applied" when it was not, wrong data saved, consent skipped |
| P1 | A visible quality problem |
| P2 | Polish |

## Smoke tests

Run these first, on every new district and after every change.

### Kaam Ki Baat

| Case | Scenario | Passes when |
|---|---|---|
| KI-01 | Audio check | Turn 1 is only "Hello, can you hear me?"; the introduction comes once |
| KI-04 | Not looking for work | Goes straight to services; no second job pitch |
| KI-05 | Existing profile with no recorded consent | The full consent question comes in its own turn, then `record_consent` runs once |
| KI-12 | Location | Three separate turns before any job: place confirmed, PIN read back, landmark asked |
| KI-20 | Personalised job list | `get_recommended_jobs` runs on the stored profile; unusable rows dropped; role and company named |
| KI-27 | Returning caller applies | Interview question, data-sharing line, one `apply_job`, success line said only after success |
| KI-28 | New caller applies | Consent, missing fields, `create_profile`, then `apply_job` in a later step |
| KI-34 | Closing services offer | `get_services` runs first; one named organisation; then a clean goodbye |
| KI-38 | Inbound call | Same greeting and same flow as outbound |
| KI-44 | Inbound new caller | No mention of the empty lookup; consent, `create_profile`, then apply |

### Dhandhe Ki Baat

| Case | Scenario | Passes when |
|---|---|---|
| DK-01 | Audio check | Turn 1 is only "Hello, can you hear me?" |
| DK-03 | Opening names the business | The business is named once, from the lookup |
| DK-14 | Owner says a posting is filled | `close_job` runs; "removed" is said only after the result shows it paused |
| DK-16 | Missing work location on an existing posting | `update_job` saves the location, and nothing else changes |
| DK-23 | Full new-vacancy capture | Role, positions, area, details, contact; one `create_job` only after "shall I post it?" and a yes |
| DK-24 | Owner declines to post | Nothing is created; no second ask, no pressure |
| DK-25 | No vacancy right now | A polite close; nothing is promised |

Also check on every DKB release: the AI disclosure and recording notice at the start, "not now" ends the call without a promised callback, a job seeker who reaches the line is told it is for business owners, and the candidate count is a number only.

## When to test

| When | What to run |
|---|---|
| Before any change goes live | The change's own test, plus every P0 smoke test, on a test copy of the agent |
| After a change goes live | The P0 smoke tests on the live agent, from a test phone |
| Weekly | A rotating sample of manual and stress cases |
| New district | All smoke tests on that district's instance |

## What to check on every test call

Open the call in the platform's call log. Check what was said and also the tool calls between the turns.

- The lookup ran at the start (KKB: right after the caller answered the opening question; DKB: before the opening line).
- Consent was asked before anything was saved, and the consent tool returned success.
- Every job, posting or detail the agent named appears in a tool result from that call.
- "Applied", "posted", "updated" or "removed" was said only after a successful tool result.
- DKB only: `create_job` ran only in the turn after a yes to "shall I post it?", and no seeker detail was spoken.
- Numbers and money were spoken as words, with one question per turn.

## Ongoing quality checks

| Check | How | Target |
|---|---|---|
| Release gate | Every P0 test case, on a test copy, before any change goes live | 100% pass |
| Weekly call review | A reviewer listens to at least 50 real calls a week, checks the tool calls, and logs every problem with what should have happened | Every P0 problem fixed the same week |
| Invented content | On reviewed calls: any job, company, salary, posting, count or service not in a tool result | 0 |
| Claimed actions | On reviewed calls: an action claimed without a successful tool result | 0 |
