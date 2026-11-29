---
title: Troubleshooting
description: Common problems with the voice agents, what usually causes them, and how to fix them.
---

Start every investigation from the call log: open the call and read the tool calls and their results between the turns.

## Both agents

| Symptom | Usual cause | Fix |
|---|---|---|
| The agent never finds a known caller or business | Phone sent without 91, or with 91 twice | Check the list format and the tool's phone parameter. The lookup needs 91 and the last ten digits |
| Every tool fails with 401 or 403 | Wrong API key, or a key for another instance | Re-enter the key in every tool |
| The same questions on every call | Memory is off, or the memory prompt is missing | Switch memory on and paste the memory prompt |
| The same test behaves differently each time | A tool or parameter name does not match the prompt | Compare names letter by letter with the tools file |
| Long pauses during lookups | Slow tool calls on the platform or the instance | Log the call ids and raise them with the platform and the Blue Dots provider |
| The agent repeats a vague line such as "it may or may not have gone through" | Some platforms wrap a tool error in their own sentence, which can mislead the model | The prompt overrides it. Report the call id if it continues |

## Kaam Ki Baat

| Symptom | Usual cause | Fix |
|---|---|---|
| Applications fail with 422 | A change in the instance's rules for the request | Read the tool result in the call log; raise it with the Blue Dots provider |
| `ACTION_LIMIT_REACHED` | The caller already applied to that job | Expected. The agent says it is already applied |
| `U18_NOT_ALLOWED` on lookup | The instance holds the caller as under 18 | Expected. The agent ends politely. Check the list source |
| `ANCHOR_NOT_FOUND` on a near search | The profile has no usable location yet | Expected. The agent falls back to text search |
| `UNSERVED_DOMAIN` from `get_services` | The instance's `network.json` has no `service_provider` participant type | Ask the Blue Dots provider to add it, or leave services out for that district |
| Jobs from another city or state | Few local jobs, or the region list in the prompt lacks the district | Load local jobs; add the region names (see [Adding a new district](/operate/voice-agents/setup/#adding-a-new-district)) |
| The agent reads "Not Available" or `${...}` aloud | A list column was empty or missing | Fix the list; report it if it continues |

## Dhandhe Ki Baat

| Symptom | Usual cause | Fix |
|---|---|---|
| `PROFILE_LIMIT_REACHED` on a new posting | The business has reached its posting limit | The agent explains. For agencies, ask the Blue Dots provider to raise the limit, or retire old postings |
| New postings stay hidden | Missing contact name or phone | The agent asks for both; check that the update went through |
| Business name saved in Hindi script | The tool description was not pasted in full | Paste the full description from the tools file |
| Salary saved wrongly | Salary sent as text | `salaryMin` and `salaryMax` must be numbers |

## Who to contact

| For | Contact |
|---|---|
| Agent behaviour, prompts, testing | Whoever owns the department's copy of the prompt repository |
| Instance APIs, keys and data | The Blue Dots provider for the department's instance |
| Voice platform, numbers, concurrency | The voice platform's support team |
| Campaigns, lists, aggregators, service organisations | The department's operations lead |
