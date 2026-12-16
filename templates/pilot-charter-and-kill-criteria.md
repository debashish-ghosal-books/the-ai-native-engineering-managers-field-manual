# Pilot Charter & Kill-Criteria Template

From *The AI-Native Engineering Manager's Field Manual*, Appendix I.

Fill this in before any work starts, and keep it to one page. Share it with the people who approve, run, or pay for the result. See Chapters 8 and 9.

## The Charter

- **Pilot name:**
- **Owner** (one named person, who also owns it in production if it succeeds):
- **Workflow problem being targeted** (the pain, in the team's words):
- **Current baseline** (today's number, written down before work starts, and today's cost per completed task in people time plus tools):
- **Proposed AI-assisted change** (what will be done differently):
- **Affected systems and teams:**
- **Data and model boundary** (which code and data the tools may see, which models are approved), and who in Security or Privacy reviewed it, with the date:
- **Access granted** (each grant, its scope, and its end date, Play 6.8):
- **Success metric** (one primary measure, tied to the baseline), its target, and the smallest change that counts, such as [median days to merged fixtures, from 3 to 1, where less than half a day is noise]:
- **Completed items needed before any call**, such as [30]:
- **Quality and risk guardrails** (what must not get worse, such as change failure rate or escaped defects):
- **What gets displaced** (which current commitment slows down or stops if this one takes priority now):
- **Run cost after the pilot** (tools, people, support, security review):
- **Token budget** (AI tool or agent pilots: a cost cap, separate from production budgets):
- **Other live experiments in this squad** (keep it to one at a time):
- **Review dates:** day 30 (is data coming in?), day 60 (stronger or weaker?), day 90 (decision). For an AI tool or agent pilot, check at day 30 that it stays inside the data boundary with no leaks, and at day 60 its effect on review queues and rework. At day 90, check whether it's ready for a second team (Chapter 8) and what it costs per completed task.

The sample below is filled in for a pilot that writes integration fixtures. Replace the bracketed values with your own.

- **Current baseline:** median [3] days from partner spec to merged fixtures over the last [10] partners, at [cost] per completed task.
- **Data and model boundary:** internal code and synthetic partner data only, approved agent, company account. Reviewed by [name, Security] on [date].
- **Access granted:** write access to one fixtures branch, ending [date].
- **Quality and risk guardrails:** the squad's rework rate and escaped defects in partner integrations don't rise.

## Kill Criteria

Agree on these before the pilot starts. If one is true at the review date, the pilot stops or comes back with a new charter.

- [ ] No data after 30 days.
- [ ] No owner when the pilot ends.
- [ ] No adoption path: the team that would use it hasn't committed to changing how it works.
- [ ] By day 90, the success metric hasn't moved by the smallest change that counts.
- [ ] A quality or risk guardrail got worse and stayed worse.
- [ ] The pilot team's rework or defect rate rises against its own baseline and against a squad outside the pilot, compared at team level, never per engineer (Play 9.10).
- [ ] Cost per completed task (Appendix L) stays above the old way after retries.
- [ ] A model update broke the workflow, and the vendor doesn't offer a pinned version or rollback before the retirement date (Appendix C, Part 3).

The day 30 review can stop a pilot. Scaling waits for the day 90 decision (keep, scale, or stop), made on at least eight weeks of data. A change becomes the default only after it holds for about a quarter and on a second team. Adoption also takes about a quarter (a starting assumption to tune), so flat usage alone at day 30 is no reason to stop.

## Decision Log

| Date | Decision (keep, change, stop, scale) | Evidence | Decided by |
|---|---|---|---|
| | | | |
