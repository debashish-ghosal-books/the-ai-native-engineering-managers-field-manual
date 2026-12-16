# Weekly AI-Native Operating Review

From *The AI-Native Engineering Manager's Field Manual*, Appendix K.

This is a 30- to 45-minute weekly review for a Line EM with the tech lead, or for a Senior EM with their Line EMs. It replaces a status meeting: the numbers and checklist answers come from the Monday audit (Appendix A), and you decide here. See Chapters 1 and 2.

## Inputs

Bring six numbers from the Monday audit (Appendix A lists their sources). They are review queue age, pull requests over the size ceiling, behavior changes merged without a human review, rework rate, lead time next to the pull request count, and red or flaky CI checks with their owners, plus any merge past a red check (Play 5.9). Compare each with its "Look closer" threshold in Appendix A, and discuss only those past it or moving toward it.

## Agenda

Time-box each item, and name who brings it.

1. **Inputs past their threshold.** For each, agree on the likely cause and one action, with an owner and a date.
2. **Review load.** Who did the most reviews, and does next week's rotation need to change (Play 7.5)?
3. **Readiness gaps.** Which demoed work isn't ready for production yet, and who tells Product this week?
4. **Incidents or near misses.** Any new postmortem (Appendix J), and whether its new check exists yet.
5. **Pilot progress.** Each pilot against its charter (Appendix I): continue, change, or stop.
6. **Context fixes.** Which stale context file, runbook, or rule from the audit gets fixed this week, and by whom.
7. **Coaching and reskilling.** One or two people to support next week, and how.

When a Senior EM runs it with Line EMs, add the squads whose numbers or practices differ sharply from the rest (Play 1.22), shared queue waits (Play 1.17), and the stage holding each squad back most (Play 2.14) each week. Each month, add overdue postmortem actions (Play 4.15), and each quarter, each squad's place on the maturity map (Play 8.10).

## Decisions

Close every review with three written answers.

- What do we standardize?
- What do we stop?
- What do we keep piloting?

If all three answers are "nothing," the review is turning into a status meeting. Change the agenda or cancel it.
