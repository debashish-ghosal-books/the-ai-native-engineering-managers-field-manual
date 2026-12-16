# AI-Assisted Incident & Postmortem Template

From *The AI-Native Engineering Manager's Field Manual*, Appendix J.

Use this for any incident or near miss that involved AI-assisted code, an agent run, or an AI tool in the workflow. Don't assign blame to individuals, and back every finding with a record you can quote. A script can draft the timeline. A named owner writes the contributing factors, which are usually several, and signs off on them. See Chapter 4.

**If data or a secret left the boundary,** first tell Security the same day (Play 6.7), rotate any exposed credential, and let Privacy and Legal decide on notifying anyone.

## The Template

**Header:** date, severity, services affected, incident lead, how it was detected, time to mitigate, and the owner of this write-up.

1. **What happened.** A plain timeline, from the first signal to recovery. Draft it from alerts, deploy logs, and chat, then check it by hand. Note the time from the first alert to the first verified hypothesis.
2. **Customer or system impact.** Who was affected, for how long, and how badly.
3. **What changed.** The pull requests, deploys, configuration changes, or agent runs in the window before the incident.
4. **Where the failure was.** Classify it before debugging further: deployment or configuration, dependency or integration, data, capacity or environment, product code, or the AI layer (a tool, an agent, a context file, or untrusted content with instructions hidden in it).
5. **What the evidence shows.** Logs, traces, CI runs, and tool-call records. Quote them, and treat the tool's own account as a claim to verify.
6. **What the author and reviewer believed at the time.** What did they think the change did, and what did they check?
7. **What context or instructions the tool had.** The model and its version, the tool's permissions, the ticket, the context and rule files it loaded, the prompt, any untrusted content it read, and anything stale or missing.
8. **Which gates could have caught it.** Tests, types, CI checks, review rules, or human approvals. If none could have, say so.
9. **What becomes automated.** The new check, test, or gate, with an owner and a date. A reminder to be more careful doesn't count.
10. **What team habit or workflow change is needed.** Name an owner for each.

**Actions.** List each action from items 9 and 10, and review the overdue ones each month (Play 4.15).

| Action | Owner | Due date | Status |
|---|---|---|---|
| | | | |

## Follow-Up

- [ ] The new check exists and has been seen to fail on the original bug.
- [ ] Context files or reference examples that misled the tool are fixed.
- [ ] The weekly operating review (Appendix K) covers the incident.
- [ ] The author of the change that caused it joined the review, blamelessly.
- [ ] For a near miss, the reviewer's or staging catch became a CI check.
- [ ] If an unattended run was involved, its controls are rechecked against Appendix C, Part 3.
- [ ] The alert's runbook entry is written or fixed (Play 4.1).

> **Sample runbook entry** (replace the bracketed values). Alert: checkout errors above [threshold] for [N] minutes. Read-only checks: recent deploys and flag changes, checkout error logs, the payment provider's status page. Blast radius: card payments fail, but browsing works. Mitigation, approved by a person: turn off the new checkout flag, or roll back.
