# Monday Morning Delivery, Verification & Bottleneck Audit

From *The AI-Native Engineering Manager's Field Manual*, Appendix A.

Run this 15-minute check every Monday before sprint planning or your staff sync. Have a script pull the numbers first (the digest in Play 1.13). Metric names follow Appendix L. See Chapters 1 and 3.

**Numbers the script pulls** (source in parentheses)

- [ ] Review queue age of each open pull request (code host).
- [ ] Pull requests over the size ceiling, about 300 changed lines not counting lockfiles and generated files, and whether each was split or walked through (Play 3.7, code host).
- [ ] Behavior changes merged without a human review (the code host's audit log).
- [ ] Reviews done per engineer, and authors over the team's limit on pull requests waiting for review (Play 1.8, code host).
- [ ] Rework rate and rollbacks ("Fixes:" lines and the deploy log).
- [ ] Red or flaky CI checks, their re-runs, their owners, and any merge past a red check (CI history and merge log).
- [ ] Lead time of items finished last week, next to the pull request count (tracker, code host).
- [ ] Agent-opened pull requests merged, and who approved each (Play 1.10, code host).
- [ ] Tickets entering this sprint without acceptance criteria, or tool-drafted tickets missing what Play 1.5 lists (tracker).

**Five questions**

1. Where did work wait last week? Look for items the tracker marked done but still in review, staging, approvals, or release. Do one or two people carry most of that load?
2. Which pull requests merged last week without failure-path evidence in the author note, or with a refactor mixed into a feature (Plays 3.5 and 3.8)? List them.
3. Did a tool loop or mislead anyone, or was a decision left out of the docs? Which README, ADR, runbook, assistant rule file, or check gets the fix?
4. Did a demo or prototype reach stakeholders without its readiness gap list, or get read as a delivery commitment (Play 9.1)?
5. Did a pilot or AI-assisted workflow create hidden work for QA, SRE, Product, or Support, or leave a partner team waiting?

**Look closer when** (starting thresholds, not from research; judge them over eight to thirteen weeks of data)

- [ ] Any pull request has waited 48 hours, not counting weekends, for a first substantive review (a comment on behavior or risk, not only on style).
- [ ] Pull request size up more than 25 percent for four weeks or longer.
- [ ] Median review queue age at double its starting level.
- [ ] Any behavior change merged without a human review.
- [ ] Rework rate or lead time rising two months in a row.
- [ ] Any CI check that has been red for more than a week without an owner.

If you could fix only one bottleneck this week, which one would most improve end-to-end delivery? Write it down, and check on Friday whether it moved.

**A sample readout** (made-up numbers, to show the format)

> Four pull requests waited over 48 hours, all for one reviewer. Of the two over the size ceiling, one was split and one walked through. Two follow-up fixes went into the export service, with no failure-path test in either author note. This week's bottleneck: move half that reviewer's queue to two other engineers.
