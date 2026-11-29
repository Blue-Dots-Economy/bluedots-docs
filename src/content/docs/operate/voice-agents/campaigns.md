---
title: Running Campaigns
description: How to prepare contact lists and run outbound calling campaigns for the voice agents, including calling hours, retries and the follow-ups the operations team owns.
---

Both agents place outbound calls from a contact list and answer an inbound number with the same conversation. This page covers the outbound side.

## Contact lists

| Column | Kaam Ki Baat | Dhandhe Ki Baat |
|---|---|---|
| Phone | 12 digits starting with 91, no plus sign, no spaces | 12 digits starting with 91, no plus sign |
| Name | `contact_name`: the person's name, optional | `company_name`: the business name, optional |
| Area | `location`: area or city, optional | Not used |

Remove duplicates, landlines and do-not-call numbers before upload. Never put a real person's number in a test campaign.

## Good practice for both agents

- **Start small.** A new list or district starts with a pilot batch. Review 20 to 30 calls before releasing the rest.
- **Retries.** At most two retries for unanswered calls, on different days and at different times.
- **Calling hours.** Agree them with the department. For seekers, for example 10:00 to 19:00, not on public holidays. Employers answer best mid-morning and mid-afternoon; avoid opening and closing times.

## Kaam Ki Baat: follow-ups the team owns

- **Call-later requests.** The `call_later_request` field records when a caller asked to be called back. Put those numbers in the next batch at the time they named.
- **Service interest.** The `service_interest` and `service_callback_slot` fields record who wants to be connected to a training or support organisation, and when. Share them daily with the organisations or the district team. The agent tells the caller "our team will make the connection", so someone must.
- **List quality.** Student lists from ITIs and polytechnics often contain contacts under 18. The agent ends those calls politely, which wastes capacity, so filter by age where the source allows.
- **Targeting.** When `input_location_had_jobs` is No, the list dialled people in a place with no jobs. Fix the list, or load jobs, before dialling that area again.

## Dhandhe Ki Baat: keeping postings fresh

- **Freshness rounds.** Call every employer with a live posting again on a schedule, for example every two weeks.
- **Test postings.** Postings made in tests are real. Use a test business, and retire every posting made in a test as soon as the test is done.
