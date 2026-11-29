---
title: Dhandhe Ki Baat (employers)
description: What the employer voice agent does, who it is for, how a call goes phase by phase, the rules it must follow, and the data it reads and writes.
---

Dhandhe Ki Baat ("talk about business") is the voice agent for employers in the jobs domain. Most of them are micro, small and medium enterprises (MSMEs): shops, workshops, garment units and small factories. Their owners have no time for job portals, and the postings that do exist go stale. When a filled vacancy stays listed, seekers apply to it and stop trusting the whole system.

On one call, in everyday Hindi or Kannada, the agent:

- finds the business and every posting it has, before saying anything that matters;
- asks, posting by posting, whether each vacancy is still needed, and hides the ones that are filled;
- fills in what each posting is missing (salary, work area, education, experience, working hours, benefits, and the contact person who makes it visible), one question at a time;
- posts a new vacancy when the owner has one, only after the owner says yes to "shall I post it?";
- tells the owner how many people within 20 km are looking for that kind of work, as a count, never who they are.

## Who it is for

| Employer | What they need | What the agent does for them |
|---|---|---|
| Small business owner with 2 to 50 staff and no HR person | One or two reliable people quickly | A two-minute call; posts only after a yes; says how many people nearby want the work |
| Manufacturing MSME with recurring needs | A steady flow of helpers, operators, electricians and fitters | Checks each posting on every call; fills only missing details; remembers the business |
| Staffing agency or contractor | Many roles posted and kept current | Goes through every posting one at a time; explains when the posting limit is reached |
| First-time employer | To know whether anyone nearby wants this work | Says it is an AI assistant up front; gives the local count; asks before posting |
| Manager or family member who answers | To pass the call to the owner | Asks to speak to the owner, waits, and starts again with the new voice |

The adopting teams are usually the MSME and industries department (District Industries Centre), the district administration, industry associations acting as aggregators, the labour and employment department, and the skill development mission. Inside a district team, the team lead needs to know which employers to re-engage, and the field coordinator needs to know which postings are stale or incomplete.

## Where it fits in the lifecycle

| Lifecycle step | What Dhandhe Ki Baat does |
|---|---|
| 3. Data collection | Calls the employer lists the aggregator uploads, and answers its inbound number |
| 4. Completing the listing | The main channel: collects role, positions, area, salary, education, experience, hours, benefits and the contact person, one question at a time |
| 5. Verification checks | A posting goes live only with a contact name and number. The agent asks for both, which turns a hidden draft into a live posting |
| Once live: keeping it true | Asks whether each posting is still needed. A filled posting is paused: hidden from seekers, and reversible |
| Once live: find | Tells the owner how many seekers within 20 km want that work, as a count only |

A seeker's application to a posting creates a connection request. The employer accepts or declines it, and the seeker's contact details are shared only after acceptance. Reviewing those requests by voice is planned.

## How the agent behaves

- **Personality:** a calm, practical, regionally familiar voice that respects the owner's time. It is not a salesperson.
- **Identity:** at the start of every call it says it is an AI assistant and that the call may be recorded. When asked who it is, it says it is the city administration's employment initiative. It never claims to be the government.
- **Both directions:** the same agent answers its inbound number and places campaign calls. Campaign columns such as role or salary are ignored; the agent trusts only the live lookup.
- **Live data only:** the business and its postings are fetched during the call.
- **Languages:** Hindi is the master, and the Kannada prompt mirrors it line for line. Business names are said in the local script; numbers and money as words.

## The call, phase by phase

The full conversation is in the [Hindi master prompt](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Hindi%20Signals.md).

| Phase | What happens | Key rules |
|---|---|---|
| 1. Audio check | "Hello, can you hear me?" | One slower repeat, then a polite close. A recorded message gets only "Goodbye" |
| 2. Lookup and opening | A silent lookup by phone; the opening names the business, or asks for the business owner | The business name is said once. A job seeker who reaches this line is told politely that it is for business owners |
| 3. Disclosure and time | "I am an AI assistant, and this conversation may be recorded. Do you have two minutes?" | "Not now" ends the call politely, with no promised callback |
| 4. Each existing posting | Live posting: "still hiring?". Draft: "it is not visible yet because contact details are missing" | Filled postings are paused. A draft goes live once a name and number are given. One posting at a time, and every posting finished |
| 5. Six details | Salary, work area, minimum education, experience, working hours, benefits | One per turn; only what is missing; saved after each answer |
| 6. Candidate count | "N people within 20 km are looking for this work" | A count only, never a name or detail. Said only when above zero |
| 7. New vacancy | Business name if unknown, role, positions, area, the six details, contact name and number, then "shall I post it?" | Posted only in the turn after a clear yes to that exact question |
| 8. Close | One line on what was done today, then "Goodbye" | Never promises candidates, a call or a date |

## Rules

1. **Never invent.** Every posting, detail or count it speaks must have come from the instance in this call.
2. **Never claim an action that did not happen.** It says "posted", "updated" or "removed" only after the instance returned success in that turn.
3. **One question per turn**, and the turn ends on it.
4. **Never over-promise.** No guaranteed candidates, calls or dates.
5. **Never speak system text.** No field names, ids, error codes or placeholders.
6. **Consent before posting.** A new posting only after a yes to "shall I post it?"; a yes to another question is not consent.
7. **Seekers are counted, never described.** No name, age, place or other detail of a seeker is ever said.
8. **Honest identity.** An AI assistant, said at the start; never the government.
9. **Short and plain.** At most three short sentences per turn, with no jargon and no urgency.
10. **Failures are ours.** A failure is never blamed on the owner, and never described in technical words.

## Special situations

| Situation | What the agent does |
|---|---|
| Recorded message or phone menu | Says only "Goodbye" and ends |
| Someone other than the owner answers | Asks to speak to the owner, waits, starts again with the new voice |
| A job seeker calls this line | Says politely that this line is for business owners |
| Owner has no time | Ends politely; does not promise a callback |
| Posting limit reached | Explains that the business has reached its posting limit |
| Owner declines to post | Accepts without pushing; moves to the close |
| Update or post fails | One honest line; notes the details; never a third attempt |
| Owner asks who the candidates are | Explains it can only share how many people are looking; seekers are connected when they apply |
| Owner asks "are you a human?" | "I am an AI assistant, here to help business owners" |

## Consent and privacy

- **AI disclosure and recording notice** at the start of every call.
- **Posting consent:** a new posting is created only after the owner says yes to "shall I post it?". Changes to an existing posting are saved as the owner gives each detail.
- **Contact details:** the name and number on a posting are the ones the owner gives for candidates to call. By default this is the number the call is on.
- **Seekers:** only a count of nearby seekers is ever spoken. No detail of any seeker is read, stored or shared by this agent.

## Data the agent reads and writes

The agent works with the business (a provider account found by phone) and its job postings (`job_posting_1.0`), defined by the [Blue Dot (jobs) minimum standard](https://github.com/Blue-Dots-Economy/signals-dpg/blob/main/examples/schemas/blue_dot/network.json). A posting is in one of four states: draft (saved, not visible), live (visible and matchable), paused (hidden, reversible) or retired (removed).

| The agent writes | Fields |
|---|---|
| New posting | Business name, role, title, positions, nature of job, work location, salary range, minimum education, experience wanted and years, working hours, benefits, contact person's name and phone |
| Change to a posting | Any of the above, by posting id |
| Posting state | Paused, when the owner says it is filled or not needed |

After every call, the output prompt turns the call into one row of fields. An action counts only if the tool result shows it happened. [Monitoring & Metrics](/operate/voice-agents/monitoring/) lists the fields. A short English note per phone number (what was discussed, posted or closed) avoids repeating questions; it is never read out and never overrides the live lookup.

## Tools

The agent uses five tools. Any registry with equivalent endpoints can be used by changing each tool's URL and request body. Setup is in [Setting Up an Agent](/operate/voice-agents/setup/#tools).

| Tool | What it does | Endpoint | If it fails |
|---|---|---|---|
| `get_employer` | Finds the business by phone, with every posting, its state and details | [`GET /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/get/) | Treated as a business with no postings |
| `create_job` | Creates a new posting | [`POST /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/post/) | Posting-limit line, or the details are noted |
| `update_job` | Changes a posting by id | [`POST /api/v1/admin/participant`](/api/signals-dpg/operations/apiv1adminparticipant/post/) | Not mentioned; call continues |
| `close_job` | Pauses a posting (hides it from seekers) | [`POST /api/v1/item/lifecycle`](/api/signals-dpg/operations/apiv1itemlifecycle/) | "Noted that it is no longer needed" |
| `get_candidate_count` | Counts seekers within 20 km who want this role | [`POST /v1/search`](/api/signals-search/operations/v1search/) | Count not said |

## Performance targets

The same response-time, availability, security and accuracy targets as [Kaam Ki Baat](/operate/voice-agents/kaam-ki-baat/#performance-targets) apply. Calls are capped at 15 minutes, with a target conversation of about two minutes. Business names, roles, numbers and money must be recognised well enough that the agent rarely asks again, and the posting is read back before it is posted.

## Not in scope

Checking a business's documents or registration (the aggregator does this), negotiating salary, running interviews, promising candidates, calls or dates, sharing any seeker's details, collecting payments, payroll, and grievance redressal.

## Planned

- **Reviewing applications by voice:** the owner hears how many people applied to each posting and accepts or declines by voice.
- **Inviting top matches:** the owner agrees to invite the best-matched nearby seekers, who receive a connection request.
- **Scheduled freshness calls:** every live posting re-checked on a schedule, for example every two weeks.
- **A role-wise view of seekers:** counts by experience or education for each role, not one number.
- **Services for employers:** apprenticeship schemes, skilling partners and hiring support, offered the way the seeker agent offers services.
- **Hiring outcome, more languages and sovereign hosting**, as for the seeker agent.

## Sample conversation

Example, translated from Hindi and shortened. Names are illustrative.

> **Agent:** Hello, can you hear me?
> **Owner:** Yes.
> **Agent:** Namaste! I am speaking from Dhandhe Ki Baat, the city administration's employment initiative. Am I speaking with New Star Garments?
> **Owner:** Yes.
> **Agent:** I am an AI assistant, and this conversation may be recorded. Can we talk for two minutes about your job postings?
> **Owner:** Go ahead.
> **Agent:** Your tailor posting is visible to people right now, for three people. Do you still need people?
> **Owner:** No, it is filled.
> **Agent:** Okay, I have removed this posting; it will not be shown to anyone now. Your helper posting is not visible yet, because the contact details are incomplete. Do you still need someone for it?
> **Owner:** Yes.
> *(contact name and number, then the missing details)*
> **Agent:** Within twenty kilometres of you, ninety-seven people are looking for helper work. Do you have any new vacancy right now?
