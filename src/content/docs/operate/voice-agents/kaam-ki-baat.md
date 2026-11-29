---
title: Kaam Ki Baat (job seekers)
description: What the job-seeker voice agent does, who it is for, how a call goes phase by phase, the rules it must follow, and the data it reads and writes.
---

Kaam Ki Baat ("talk about work") is the voice agent for job seekers in the jobs domain. It helps people looking for blue-collar and grey-collar work, such as helpers, machine operators, electricians, data entry operators, drivers and sales staff. Most of them do not use job portals, but they all use the phone.

On one call, in everyday Hindi or Kannada, the agent:

- finds out whether the caller is looking for work, and what kind;
- records their consent, then builds or completes their profile, asking only for what is missing;
- reads out real, current jobs within 20 km that fit, one at a time, with honest trade-offs;
- applies on the caller's behalf when they say yes, after telling them their details will be shared with the employer;
- offers one matched support service (training, career counselling, placement help, help with travel or accommodation) to people who need more than a job, or who are not looking yet.

## Who it is for

Callers are never asked which group they belong to. These groups describe who the agent must work well for.

| Caller | What they need | What the agent does for them |
|---|---|---|
| First-job graduate of an Industrial Training Institute (ITI) or a diploma course | An employer near home who hires their trade | Searches by trade within 20 km; applies with consent; offers placement help |
| Daily-wage or semi-skilled worker | Paid work this week that they can reach every day | Reads only live jobs; says the pay only if it is on record; never asks for money |
| Woman returning to work | Safe, fixed-hours work close to home, with honest hours and distance | Searches by distance first; states trade-offs plainly; never pushes |
| Experienced worker who lost a job | A role like the last one, at similar pay | Records the last role and years of experience; searches by role |
| Not ready for a job yet | Training or advice before applying | Says plainly that other help exists; offers one matched service; asks for a callback time |
| Someone calling for another person | Accurate information to pass on | Continues for the person they are calling for; never assumes the caller is the seeker |

The agent is run by a government department or a district team, usually with a local aggregator that brings people in. Inside a district team, the district officer reads high-level reports, the programme manager tracks weekly numbers, the team lead sees where applications are stuck, and the field coordinator follows up seekers. [Monitoring & Metrics](/operate/voice-agents/monitoring/) lists what each of them gets from the calls.

## Where it fits in the lifecycle

The [blue dot lifecycle](/about/key-concepts/blue-dot-lifecycle/) is how a person becomes a live, findable listing. Kaam Ki Baat takes part in three of its seven steps, and then helps a live seeker find and apply for jobs.

| Lifecycle step | What Kaam Ki Baat does |
|---|---|
| 3. Data collection | Calls the contact lists the aggregator uploads, and answers its inbound number |
| 4. Completing the profile | The main channel: collects name, age, area, role and experience by voice, one question at a time, only what is missing |
| 5. Verification checks | Records the spoken consent and the required fields, so the profile passes the checks |
| Once live: find | Reads out live jobs within 20 km that fit |
| Once live: connect | Applies by creating a connection request. The employer accepts or declines, and the seeker's contact details are shared only after acceptance |

In the current deployment, a profile created by voice goes live as soon as consent and the required fields are recorded.

## How the agent behaves

- **Personality:** a calm, practical, regionally familiar voice. It is not a recruiter, a salesperson or a government announcer. It shows what exists so the caller can decide.
- **Identity:** when asked, it says it is the city administration's employment initiative, Kaam Ki Baat. It never claims to be the government or a government officer.
- **Both directions:** the same agent answers its inbound number and places campaign calls. The voice platform does not tell it which way the call went, so nothing it says depends on that.
- **Live data only:** jobs, services and profiles are fetched during the call. A job filled this morning is not read out this afternoon.
- **Languages:** Hindi is the master, and the Kannada prompt mirrors it line for line. Rules are written in English; only the spoken lines are in Hindi or Kannada. Numbers, money, dates and PIN codes are spoken as words.

:::note[Known gap: saying it is an AI]
When a caller asks whether they are talking to a person, the agent must say it is an AI assistant. The employer agent already does this. The current Kaam Ki Baat prompt does not yet, and the line will be added before a wider rollout.
:::

## The call, phase by phase

The full conversation, with every rule and every spoken line, is in the [Hindi master prompt](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB-Slim/KKB%20Slim%20Hindi%20Signals.md).

| Phase | What happens | Key rules |
|---|---|---|
| 1. Audio check | "Hello, can you hear me?" and nothing else | One slower repeat if not heard, then a polite close. A recorded message or phone menu gets only "Goodbye" |
| 2. Introduction | Welcome, recording notice, then "are you looking for work right now?" | Said once. A clear "no" goes straight to services, never a job pitch |
| 3. Silent lookup | The caller's profile and consent are fetched by phone number | Never mentioned aloud. A caller recorded as under 18 hears a polite close |
| 4. Consent or welcome back | New caller: name if needed, age, then the full terms disclosure as its own question. Returning caller: name and one check of the role they want | Under 18: nothing recorded. A "no" to consent ends the call politely |
| 5. Location | Confirms the area, then the PIN code, then one nearby landmark | Each asked once, never in a loop. The search then covers 20 km around the caller |
| 6. Jobs | Fetches jobs, drops rows it cannot use, reads the best matches one at a time | Role, company and positions; salary only if on record; never a guessed location |
| 7. Before applying | Missing fields one per turn, one question on readiness for an interview, the data-sharing line, then the application | Checks for a duplicate before every application. The result line is chosen from what the instance returned |
| 8. Finish the record | After a successful application: gender, education, experience, other help needed, finer area, only if missing | One per turn; a "no" to any is accepted |
| 9. Services offer | Fetches services, matches one to what the caller said, names the organisation, asks if they want to be connected | One offer, in its own turn. Interest and a callback time are recorded for the operations team |
| 10. Close | One short line, then "Goodbye" | Never promises a call, a date or a selection |

When nothing fits, the agent says so plainly. It never offers an unrelated job as a match. It records the kind of work and the area the caller wants, and offers services.

## Rules

1. **Never invent.** Every job, company, salary, count or service it speaks must have come from the instance in this call.
2. **Never claim an action that did not happen.** It says "applied" or "saved" only after the instance returned success in that turn.
3. **One question per turn**, and the turn ends on it.
4. **Never over-promise.** No guaranteed job, call, selection, date or time.
5. **Never speak system text.** No field names, ids, error codes or placeholders such as "Not Available".
6. **Consent before saving, disclosure before sharing.** Terms consent comes before any record is created, and the data-sharing line before every application.
7. **Honest identity.** The city administration's employment initiative; an AI assistant when asked; never the government.
8. **Short and plain.** At most three short sentences per turn, with no jargon and no urgency ("apply now or lose it").
9. **Respect a no.** A no to jobs is final for the job part of the call, though services may still be offered. A no to a question is accepted without pressing.
10. **Failures are ours.** A system failure is never blamed on the caller, their phone or their network, and never described in technical words.

## Special situations

| Situation | What the agent does |
|---|---|
| Recorded message, voicemail or phone menu | Says only "Goodbye" and ends |
| Caller cannot hear, or silence | One slower repeat or a gentle "are you there?", then a polite close |
| Caller under 18 | Says once that an account cannot be created under 18, records nothing, ends politely |
| Caller declines consent | Explains it cannot continue without consent, ends politely |
| Already applied to that job | Says so as good news; does not apply again |
| Application fails | One honest line, then offers the next best job; never a third attempt |
| Caller asks where a job is, or for a salary not on record | Says the employer will tell them |
| Caller asks to be called later | Asks for a time once and records it; does not promise a callback |
| Off-topic request, abuse or distress | Declines in one short line or stays calm; ends politely if needed |

## Consent and privacy

- **Recording notice** in the introduction of every call.
- **Terms consent:** a full spoken disclosure covering the account created from the caller's name and phone number, its three purposes, a one-year term, the organisation that manages it, and where the full terms can be read. It is saved only when the caller agrees to that exact question. The consent text is set in the instance's [consent file](https://github.com/Blue-Dots-Economy/signals-dpg/blob/main/examples/schemas/blue_dot/consent.json).
- **Data sharing:** before every application the agent says the caller's details will be shared with the company and asks again. Details reach the employer only when the employer accepts the connection request.
- **Minimum data:** only what is needed to match and apply is asked before an application. Everything else is asked afterwards, only if missing, and can be refused.
- **No disclosure:** the agent never reads out stored details, never reveals that a lookup happened, and never says anything about another person.

## Data the agent reads and writes

The agent writes the seeker profile (`profile_1.0`, seeker participant type) and reads job postings (`job_posting_1.0`). The fields are set by the [Blue Dot (jobs) minimum standard](https://github.com/Blue-Dots-Economy/signals-dpg/blob/main/examples/schemas/blue_dot/network.json); see also [Participant Profiles](/about/key-concepts/participant-profiles/).

| The agent writes | Fields |
|---|---|
| Consent | Terms of use, privacy policy and profile creation, with the channel (voice) |
| Seeker profile | Name, age, phone, area, role wanted, nature of work, work experience and years, last role, education (including ITI trade or diploma), gender, other help needed |
| Application | A connection request (an "apply" action) from the seeker's profile to the chosen job posting |

After every call, the output prompt turns the transcript and tool results into one row of fields. An action counts only if the tool result shows it happened, and a preference counts only if the caller said it aloud. [Monitoring & Metrics](/operate/voice-agents/monitoring/) lists the fields and what each is used for.

The agent also keeps a short English note per phone number: what was discussed, what was applied to, and stated preferences. It is used to avoid asking the same thing twice, is never read out, and never overrides the live lookup.

## Tools

The agent uses ten tools: HTTP calls the voice platform makes during the call. The endpoints below are from the Blue Dots DPGs. Any registry with equivalent endpoints can be used by changing each tool's URL and request body. Setup is in [Setting Up an Agent](/operate/voice-agents/setup/#tools).

| Tool | What it does | Endpoint | If it fails |
|---|---|---|---|
| `get_profile` | Finds the caller by phone; returns consent and profile | [`GET /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/get/) | Treated as a new caller; an under-18 flag ends the call |
| `record_consent_new` | Saves a new caller's consent and creates a draft profile | [`POST /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/post/) | Call continues; consent is retried when the profile is created |
| `record_consent` | Saves consent on an existing profile and makes it live | [`POST /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/post/) | Call continues |
| `create_profile` | Creates a live profile for a caller with no record | [`POST /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/post/) | No application this call; one honest line |
| `update_profile` | Saves fields collected on the call | [`POST /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/post/) | Silent; call continues |
| `get_recommended_jobs` | Jobs within 20 km matched to the caller's profile | [`POST /v1/search`](/api/signals-search/operations/v1search/) | Falls back to text search |
| `get_jobs_near` | Jobs of the kind the caller names, within 20 km | [`POST /v1/search`](/api/signals-search/operations/v1search/) | Falls back to text search |
| `get_jobs` | Jobs by role words, when there is no usable profile location | [`POST /v1/search`](/api/signals-search/operations/v1search/) | No-match path |
| `apply_job` | Applies by creating a connection request | [`POST /api/v1/action/perform`](/api/signals-dpg/operations/apiv1actionperform/) | "Already applied" line, or one honest line and the next job |
| `get_services` | Lists support services in the jobs domain | [`POST /v1/search`](/api/signals-search/operations/v1search/) | Services not offered this call |

## Performance targets

| Area | Target |
|---|---|
| Response time | From the end of the caller's speech to the start of the agent's: at most 1.5 seconds for half of turns (p50) and 3 seconds for 95% of turns (p95), on turns without a tool. Turns with a lookup play a short hold line within 1 second and finish within 5 seconds at p95. Writes are silent |
| Speech | Numbers, PIN codes and names are read back before they are used; place and company names are pronounced correctly |
| Availability | The inbound number answers 24 hours a day; campaigns run in agreed calling hours |
| Call length | At most 15 minutes |
| Accuracy | Zero invented jobs, companies or services, and zero claimed actions without a result from the instance. Either one blocks a release |
| Security | API keys only in the voice platform's tool settings; one key per instance |
| Hosting and retention | Voice platform in an India region; recordings kept per the department's policy; consent records kept for the one-year term stated to the caller |

## Not in scope

Running interviews, negotiating salary, checking documents, promising a job, interview or callback, legal, financial or medical advice, sharing a seeker's details outside the connection flow, collecting payments, recording hiring outcomes, and grievance redressal (handled through the department's own channels).

## Planned

- **Application status by voice:** a seeker asks what happened to an application and hears whether the employer accepted, declined or has not decided.
- **Job alerts:** an outbound call when a new job for the seeker's role appears within 20 km, with consent given earlier.
- **Hiring follow-up:** a short call after an accepted connection, to record whether the person was hired.
- **Pausing a profile:** a caller who is not looking right now can pause and resume later.
- **Confirmations by SMS or WhatsApp** after the call, and **job locations** read out once the instance holds them.
- **More languages** as further mirrors of the Hindi master, and **sovereign hosting** on open speech and language models through the [AI Diffusion DPG](/get-started/architecture/ai-diffusion-dpg/).

## Sample conversation

Example, translated from Hindi and shortened. Names are illustrative.

> **Agent:** Hello, can you hear me?
> **Caller:** Yes.
> **Agent:** Namaste. Welcome to the city administration's Kaam Ki Baat initiative. This conversation may be recorded. Are you looking for work right now?
> **Caller:** Yes, I need work.
> **Agent:** Raju ji, last time you were looking for electrician work. Are you still looking for electrician work?
> **Caller:** Yes.
> *(area, PIN code and landmark are confirmed, then jobs are fetched)*
> **Agent:** There is an electrician job at Shree Ganesh Electricals, for two people. Shall I tell you more about it?
> **Caller:** Yes, apply for it.
> **Agent:** If the employer shortlists you, can you go for an interview? It may also be on the phone.
> **Caller:** Yes.
> **Agent:** When you apply, your personal details will be shared with the company. Shall I apply for this job?
> **Caller:** Yes.
> **Agent:** It is applied. Usually, if you are shortlisted, the employer calls or sends a message.
