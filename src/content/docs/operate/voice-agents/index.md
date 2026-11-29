---
title: Voice Agents
description: The two published voice agents for the jobs domain, Kaam Ki Baat for job seekers and Dhandhe Ki Baat for employers, what they need from a voice platform, and what a team needs before it starts.
---

The jobs domain (Blue Dot) has two voice agents. Each one works over an ordinary phone call, in everyday Hindi or Kannada, so people who do not use job portals can still take part.

| Agent | Who it talks to | What one call does |
|---|---|---|
| [**Kaam Ki Baat (KKB)**](/operate/voice-agents/kaam-ki-baat/), "talk about work" | Job seekers | Records consent, builds or completes the seeker's profile, reads out live jobs within 20 km, applies for them, and offers one support service such as training or counselling |
| [**Dhandhe Ki Baat (DKB)**](/operate/voice-agents/dhandhe-ki-baat/), "talk about business" | Employers, mostly small businesses (MSMEs) | Checks whether each of the business's postings is still needed, hides filled ones, fills in missing details, posts new vacancies, and says how many seekers nearby want that work |

The two agents work as a pair. KKB keeps seeker profiles current and turns calls into applications. DKB keeps job postings current, so KKB never reads out a job that was filled last month. Each agent answers its own inbound number and also places outbound campaign calls, with the same conversation either way.

## What you receive

Each agent is a set of published, openly licensed files, not a hosted service. A team loads the files onto its own voice platform and points the tools at its own Blue Dots instance. Everything is in the [AI-Agent-Prompts repository](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts).

| File | What it is | KKB | DKB |
|---|---|---|---|
| Conversation prompt, Hindi | The master: every rule and every spoken line | [KKB Slim Hindi Signals.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB-Slim/KKB%20Slim%20Hindi%20Signals.md) | [DKB Hindi Signals.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Hindi%20Signals.md) |
| Conversation prompt, Kannada | A line-for-line mirror of the Hindi master | [KKB Slim Kannada Signals.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB-Slim/KKB%20Slim%20Kannada%20Signals.md) | [DKB Kannada Signals.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Kannada%20Signals.md) |
| Output prompt | The fields recorded for every call | [KKB Slim Output.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB-Slim/KKB%20Slim%20Output.md) | [DKB Output.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Output.md) |
| Memory prompt | The short note kept per phone number between calls | [KKB Memory.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB/KKB%20Memory.md) | [DKB Memory.md](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Memory.md) |
| Tool definitions | Every tool the agent calls (parameters, endpoint, request body) plus call inputs and voice settings | [KKB Slim Tools.json](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB-Slim/KKB%20Slim%20Tools.json) | [DKB Tools.json](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Tools.json) |
| Test cases | Scenario, what to say, expected response, priority | [KKB Inbound and Slim.csv](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/Test%20Cases/KKB%20Inbound%20and%20Slim.csv) (60 cases) | [DKB.csv](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/Test%20Cases/DKB.csv) (50 cases) |

The fields of a seeker profile and a job posting are set by the [Blue Dot (jobs) minimum standard](https://github.com/Blue-Dots-Economy/signals-dpg/blob/main/examples/schemas/blue_dot/network.json). The endpoints the tools call are in the [Signals API](/api/signals-dpg/) and [Signals Search API](/api/signals-search/) references.

## How the pieces fit

On the voice platform, an agent is four things: a conversation prompt, a set of tools (HTTP calls), a memory prompt and an output prompt, plus voice and timing settings. Nothing about jobs, seekers or businesses is stored in the agent. It reads and writes the Blue Dots instance live, during the call. Adding a district means pointing the tools at that district's instance and binding a phone number, not rewriting the agent.

<pre class="mermaid">
flowchart LR
  P[Seeker or employer] -- inbound call or campaign --> V[Voice platform<br/>prompt, tools, memory, output]
  V -- tools, during the call --> S[Blue Dots instance<br/>Signals and Signals Search]
  V -- one row per call --> R[Output fields<br/>reports and dashboard]
</pre>

The agents do not depend on Blue Dots or on one voice platform. Any registry that offers equivalent operations can be used by changing each tool's URL and request body, and any voice platform with the capabilities below can run the prompts unchanged.

## What your voice platform must provide

Check each capability before choosing or changing a platform. Both agents need the same ones.

| Capability | Why the agents need it | Required |
|---|---|---|
| Inbound numbers and an outbound dialler with campaigns | One number per agent and language; contact lists dialled with retries and calling hours | Yes |
| Per-call inputs from the contact list or the caller's number | The prompts read the contact's name, phone number, area and memory | Yes |
| Speech recognition in Hindi and Kannada, including mixed Hindi and English | Callers speak everyday, mixed language on ordinary phones; owners use English role names | Yes |
| Speech synthesis in Hindi and Kannada from the local script, with a calm female voice | Spoken lines are written in the local script; numbers are written as words | Yes |
| A language model with tool calling and a long system prompt | The Hindi KKB prompt is about 170 KB of text; the model decides when to call each tool | Yes |
| HTTP tools with method, URL, headers, a JSON body template filled from parameters, parameters with allowed values, and a description per tool | The tools listed in [Setting Up an Agent](/operate/voice-agents/setup/) | Yes |
| The full tool result, including error bodies, returned to the model | The agent chooses its next line from what the instance returned, for example "already applied" | Yes |
| Turn-taking controls: interruption on or off, minimum speech to interrupt, silence before replying, silence before a nudge, maximum call length, agent does not speak first | See [voice settings](/operate/voice-agents/setup/#voice-and-turn-taking-settings) | Yes |
| Memory per phone number, written by a memory prompt | Returning callers are not asked the same thing twice | Yes |
| Post-call extraction into named fields by an output prompt, exportable | Reporting and the dashboard | Yes |
| Call log with transcript, tool calls (arguments and results) and recording | Testing and weekly review depend on seeing the tool calls | Yes |
| An optional hold line per tool | Lookups can play "one minute" while they run; writes stay silent | Recommended |
| Per-turn timestamps in the call log or an export | Measuring turn latency | Recommended |
| An API to read calls and update agents | Reporting, and deploying prompt changes without retyping | Recommended |
| India-region hosting and configurable retention for recordings | The department's data rules | As per policy |

## Access you need

| Access | From | Notes |
|---|---|---|
| Voice platform account | The platform, in the department's organisation | Admin for the operations lead; viewer for reviewers |
| Instance API base URL | The Blue Dots provider | One per district instance |
| API key and acting organisation id | The Blue Dots provider | Keep private. Enter them only in the tool settings on the platform, never in a prompt or a shared file |
| Phone numbers | A telephony provider, usually through the voice platform | One inbound number per agent and language; an outbound caller id |
| Prompt repository | [AI-Agent-Prompts](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts) on GitHub | Write access for whoever makes changes, or a fork owned by the department |
| Test phones | The department | Numbers that are never real users, and one with no record on the instance for new-caller tests. For DKB, also a test business |

## Pages in this section

1. [Kaam Ki Baat (job seekers)](/operate/voice-agents/kaam-ki-baat/): what the seeker agent does, how a call goes, and its rules.
2. [Dhandhe Ki Baat (employers)](/operate/voice-agents/dhandhe-ki-baat/): what the employer agent does, how a call goes, and its rules.
3. [Setting Up an Agent](/operate/voice-agents/setup/): voice settings, prompts, call inputs, tools, and adding a district.
4. [Running Campaigns](/operate/voice-agents/campaigns/): contact lists, calling hours, retries and follow-ups.
5. [Testing & Quality](/operate/voice-agents/testing/): the test cases, smoke tests and what to check on every call.
6. [Monitoring & Metrics](/operate/voice-agents/monitoring/): the funnels, the insights a department can act on, and daily and weekly checks.
7. [Troubleshooting](/operate/voice-agents/troubleshooting/): common symptoms and fixes.
8. [Changes, Scaling & Go-Live](/operate/voice-agents/changes-and-go-live/): changing a prompt safely, planning for more districts, and the go-live checklist.

For how a voice platform connects to Signals, see [Voice Bots](/get-started/voice-bots/) and [Voice Agent Prompts](/deploy/agents/voice-agent-prompts/).
