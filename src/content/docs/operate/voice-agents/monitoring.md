---
title: Monitoring & Metrics
description: The fields each voice agent records per call, the funnels and insights a department can act on, and the daily and weekly checks for the operations team.
---

After every call, the voice platform turns the transcript and the tool results into one row of fields, using the agent's output prompt ([KKB](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/KKB-Slim/KKB%20Slim%20Output.md), [DKB](https://github.com/Blue-Dots-Economy/AI-Agent-Prompts/blob/main/Blue%20Dots/DKB/DKB%20Output.md)). The rule for every field is the same: an action counts only if the tool result shows it happened. Nothing is filled from the contact list, the stored profile or the agent's own words.

## Kaam Ki Baat: fields per call

| Field group | Fields | Why it is recorded |
|---|---|---|
| Reach | `call_answered`, `call_engaged` (three or more real turns) | Separates list quality (no answer) from conversation quality (answered but did not engage) |
| Intent | `jobs_interest`, `user_intent`, `primary_topic` | How many callers want work now, and what they came for |
| Consent | `consent_status` (given, declined, not applicable) | A drop here means the disclosure is losing people; it is also the record of consent |
| Jobs | `jobs_fetched`, `jobs_shown`, `jobs_offered_count`, `job_roles_offered`, `jobs_recommended` | Proves every job spoken came from the instance, and shows which roles are actually available near callers |
| Applications | `applied_to_job`, `applications_count`, `jobs_applied`, `jobs_failed_to_apply` (with the reason), `ready_for_interview` | The main outcome; failure reasons separate "already applied" from a setup fault |
| Fit and gaps | `job_no_match`, `preference_mismatch_reason`, `preferred_location`, `input_location_had_jobs` | Which roles and areas need jobs, and which campaigns dialled people in places with no jobs |
| Location | `home_area`, `pin_code`, `nearest_landmark` | Where the seeker lives, so the search covers 20 km around them |
| Needs beyond jobs | `services_pitched`, `service_offered`, `service_need_matched`, `service_interest`, `service_callback_slot` | What help seekers need besides a job, and who wants to be connected to which organisation |
| Follow-up | `drop_reason`, `call_later_request`, `asked_job_location`, `final_summary` | Why calls end early, who asked to be called back, and a short factual record for reviewers |

### How intent is measured

1. **Stated intent (`jobs_interest`):** the answer to "are you looking for work right now?". Yes, No, or Unclear (the agent treats Unclear as a yes and continues).
2. **Shown intent (`user_intent`):** what the caller actually did: Job Application (an application went through), Job Search, Profile Update, General, or NA (no engagement). An application counts only if the instance confirmed it.
3. **High intent:** the caller said they want work and heard at least one real job (`jobs_interest` is Yes and `jobs_offered_count` is one or more).

### Seeker funnel

| Metric | Definition | From |
|---|---|---|
| Answer rate | Answered calls / dialled | Platform call log; `call_answered` |
| Engagement | Engaged calls / answered | `call_engaged` |
| Wants work | Callers who said yes / answered | `jobs_interest` |
| High intent | Wants work and heard at least one job / answered | `jobs_interest`, `jobs_offered_count` |
| Application rate | Calls with a successful application / answered | `applied_to_job` |
| Intent to application | Successful applications / high-intent calls | `applied_to_job` |
| Consent completion | Consent given / consent asked | `consent_status` |
| Apply failure rate | Failed applications / attempts, by reason | `jobs_failed_to_apply` |
| No-match share | No-match calls / calls where jobs were discussed | `job_no_match` |
| Service interest | Callers wanting a service / services offered | `service_interest` |

## Dhandhe Ki Baat: fields per call

| Field group | Fields | Why it is recorded |
|---|---|---|
| Freshness | `job_status` (active, closed, unverified, not applicable) | The share of postings confirmed true, and how many stale ones were removed |
| Details | `job_role_value`, `num_vacancies_value`, `salary_value`, `location_value`, `qualification_value`, `fields_updated` | Which details owners confirm or correct; complete postings get better applicants |
| Hiring intent | `new_job_mentioned` and the new job's role, vacancies, salary, location and qualification | What employers want to hire now, by role and area |
| Posting | `posting_consent` (given, declined), `new_job_posted` | Separates "the owner said no" from "the post failed" |
| Seekers nearby | `talent_insights_shown` | Whether the owner heard the count of seekers nearby |
| Record | `final_summary` | A short factual record for reviewers |

### Employer funnel

| Metric | Definition | From |
|---|---|---|
| Answer rate | Answered calls / dialled | Platform call log |
| Verification rate | Postings confirmed open or closed / postings asked about | `job_status` |
| Stale postings removed | Postings paused after "filled" / postings asked about | `job_status` = closed; `close_job` result |
| Completeness | Postings with all details / postings discussed | `fields_updated` and the posting on the instance |
| Drafts made live | Drafts turned live / drafts discussed | `update_job` result with a contact |
| Hiring intent | Owners who mentioned a new vacancy / answered | `new_job_mentioned` |
| Posting conversion | New postings created / owners who mentioned a vacancy | `new_job_posted` |
| Posting consent | Consent given / consent asked | `posting_consent` |

Targets for both funnels are agreed with the department after the first month of data, per district and list source.

## What the department can act on

| What the calls show | From | Who acts on it |
|---|---|---|
| The roles seekers want, by area | KKB `job_roles_offered`, `preferred_location`, profile role | The department and the employer campaigns: which employers to bring in |
| Roles and areas with no matching jobs | KKB `job_no_match`, `preference_mismatch_reason`, `input_location_had_jobs` | District team: where to find jobs. Campaign team: which lists to stop dialling |
| Needs beyond jobs: training, counselling, placement, financial, travel | KKB `service_need_matched`, `otherHelpNeeded` on the profile | Skill development mission and service organisations: which courses and support to offer where |
| Who wants to be connected to a service, and when | KKB `service_interest`, `service_callback_slot` | Service organisations: same-day follow-up |
| Readiness for interviews | KKB `ready_for_interview` | Employers and job fairs: who can attend |
| The roles employers want, by area | DKB `new_job_role`, `new_job_location` | Seeker campaigns: whom to call next. Skill development mission: which courses |
| Stale postings by area and sector | DKB `job_status` | District team: which employers to re-engage |
| Missing details | DKB `fields_updated` | Field coordinators: which postings to complete |
| Roles with many openings and few seekers, and the reverse | DKB `get_candidate_count` results against postings | The department |
| Why calls end early | KKB `drop_reason`, `call_later_request`; DKB call length and `final_summary` | Operations: calling hours, list quality, retry timing |

## Sample dashboards

:::note[Figures coming soon]
Sample operations dashboards for each agent, built from the output fields of real calls on the live Hindi agents in October 2026, will be added here.
:::

## Call performance

Both agents are measured the same way.

| Metric | Definition |
|---|---|
| Turn latency, p50 and p95 | From the end of the caller's speech to the start of the agent's, per turn; reported separately for turns with and without a tool call |
| Tool latency and error rate, per tool | Request sent to response received; failed calls / calls, split by error code |
| Dead air | Turns with more than 3 seconds of silence from the agent |
| Early hang-up | Answered calls ending in under 20 seconds |
| Call length | Median and 90th percentile; calls reaching the 15-minute limit |
| Barge-in | Share of agent turns the caller talked over, and whether the agent stopped |

Turn and tool latency need per-turn timestamps from the voice platform.

## Speech quality, per language

Report Hindi and Kannada separately, from a labelled sample of at least 100 caller turns per language each month, split by quiet and noisy calls and by mixed-language speech.

| Metric | Definition |
|---|---|
| Recognition word error rate | Words wrongly recognised, missed or added / words spoken, against a human transcript |
| Entity accuracy | Phone numbers, PIN codes, ages, money, place and business names saved exactly as said |
| Re-ask rate | Turns where the agent had to ask again because it did not understand |
| Unclear-speech rate | Caller turns the recogniser marked as no audio or unclear |
| Pronunciation errors | Names, places, numbers and money spoken wrongly by the synthesised voice |
| Voice quality | Mean reviewer score, 1 to 5, for naturalness and clarity |
| Wrong language or script | Agent turns in the wrong language, or English words that should have been translated |

## Daily checks

| Check | Fields | Act when |
|---|---|---|
| Calls placed, answered, engaged | `call_answered`, `call_engaged`, platform call log | Answer rate falls sharply: check numbers, caller id, calling hours and list quality |
| KKB applications | `applied_to_job`, `applications_count`, `jobs_failed_to_apply` | Failures rise: read the failure reasons in [Troubleshooting](/operate/voice-agents/troubleshooting/) |
| KKB no-match calls | `job_no_match`, `preferred_location`, `job_roles_offered` | High in one area or role: tell the district team which jobs are missing |
| KKB service interest | `service_interest`, `service_callback_slot` | Pass to the service organisations the same day |
| DKB freshness | `job_status` | Many "unverified": calls end before the posting question, so review the opening |
| DKB new postings | `new_job_mentioned`, `posting_consent`, `new_job_posted` | Consent given but not posted: check the posting limit and contact fields |
| Writes failing | Tool results in the call log | Raise the same day, with the call ids |

## Weekly checks

- **Listen to at least 50 calls per agent.** Mix applications, failures, drop-offs, long and short calls. Log every problem with the call id, what was said and what should have been said.
- **Review the funnels, the needs and the gaps** with the district team.
- **Share employer demand** (roles employers want, by area) with the seeker-side team.
- **Re-engage employers** whose postings are stale or incomplete.
- **Check speech quality** on the monthly labelled sample.

## Red flags: stop and fix the same day

- The agent names a job, company, salary, posting, detail, count or service that was not in a tool result.
- The agent claims "applied", "saved", "posted", "updated" or "removed" without a successful tool result.
- A record is saved without consent being asked, or a posting created without the owner's yes.
- The agent speaks any detail of a seeker to an employer.
- The agent reads out an id, a field name, "Not Available" or a placeholder such as `${location}`.
- Every call fails at the same tool, usually a key, URL or instance problem.
