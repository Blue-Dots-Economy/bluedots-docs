---
title: Changes, Scaling & Go-Live
description: How to change a voice agent's prompt safely, what to plan when adding districts, and the checklist to complete before an agent takes real calls.
---

## Making changes safely

1. **Start from a call.** Every change starts from a real call or a failed test that shows the problem. Note the call id and what should have happened.
2. **Change the Hindi master first**, in the repository. Make the smallest change that solves the problem, and put it where the agent will be when it needs the rule.
3. **Log it** beside the prompt, for example in a CHANGELOG file: the problem, the change and the files touched.
4. **Paste it into a test copy** of the agent and run the change's own test plus the P0 smoke tests.
5. **Paste it into the live agent**, then run the P0 smoke tests again.
6. **Mirror it to Kannada.** The English rules stay word for word; only the spoken lines are translated.
7. **Record the calls that show it working.** A change is not done until a call shows it working.

:::caution[Keep the repository as the source]
Never edit the live agent on the platform without copying the change back to the repository. The next update from the repository will silently undo it. For the same reason, if a platform page ever shows an empty prompt, do not save it; update from the repository instead.
:::

Everything above can be done by hand. The repository also has an optional toolkit, [Prompt Tuner](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/tree/main/Prompt%20Tuner), that automates parts of it: checks, generating test cases and deployment.

## Scaling to more districts

| Area | What to plan |
|---|---|
| Concurrent calls | A limit per agent, sized from the largest campaign batch per hour |
| Numbers | One inbound number per agent and language per district, or one state number |
| Instances | One Blue Dots instance per district, or one state instance with district filters. Decide with the Blue Dots provider |
| Jobs and services (KKB) | Live postings and service providers in each district before campaigns start |
| Employers (DKB) | An aggregator per district, such as an industry association or the District Industries Centre, to bring businesses in |
| People | An operations lead, one or two call reviewers per active district, and a named contact at the Blue Dots provider |
| Cost | Per-minute voice and telephony cost. Estimate it from average call length times expected calls; DKB calls are short. See [Cost & Sizing](/about/cost-and-sizing/) |
| Sovereign hosting | The same prompts on open speech and language models on Indian infrastructure, tested side by side for quality and speed before moving live traffic |

## Go-live checklist

What must be true before an agent takes real calls for a new department or district.

| # | Task | Owner |
|---|---|---|
| 1 | An organisation for the department on the voice platform, and the agent built from the repository ([Setting Up an Agent](/operate/voice-agents/setup/)) | Operations lead, with the voice platform |
| 2 | The API key and acting organisation id for the department's instance, entered in every tool | Blue Dots provider |
| 3 | Inbound numbers bound to the agent; outbound caller id set | Operations lead, with the voice platform |
| 4 | A fork of the prompt repository owned by the department, or write access to it | Operations lead |
| 5 | Test phones registered, one with no record on the instance; for DKB, a test business | Operations lead |
| 6 | Smoke tests on the department's numbers, with all P0 cases passing ([Testing & Quality](/operate/voice-agents/testing/)) | Operations lead and call reviewers |
| 7 | A pilot campaign of 100 to 200 contacts run and reviewed | Operations lead and call reviewers |
| 8 | Daily and weekly monitoring owners named ([Monitoring & Metrics](/operate/voice-agents/monitoring/)) | Department |
| 9 | KKB only: service organisations briefed to receive connection requests | Department |
