# Hiring, Onboarding & Team Reskilling Toolkit

From *The AI-Native Engineering Manager's Field Manual*, Appendix D.

Use this to line up interview loops, new-hire ramps, reskilling for the current team, and calibration that scores judgment. See Chapters 7 and 8.

## Section 1: Interview Loop Design

**Loop checklist**

- [ ] Recruiting or HR has agreed on the loop. Every candidate gets the same exercise on a synthetic codebase and the same approved tool, with accommodations in both halves of each round.
- [ ] At least one open-tool live debugging round: a broken multi-file service with a bug that reproduces every time (concurrency bugs only for roles that own concurrent systems).
- [ ] At least one flawed pull request critique: clean-looking generated code with a hidden authorization gap, N+1 query, or missing failure recovery.
- [ ] One design round where requirements change halfway through.
- [ ] Every open-tool round ends with a tools-off defense of the candidate's own choices.
- [ ] Interviewers agree that fast scaffolding counts in a candidate's favor, without marking down a candidate new to the standard tool. They also agree that the no-hire signals in the scale below end the loop, however clean the code (Plays 7.10, 7.11).
- [ ] Closed-book deep dive only where first-principles recall is part of the job (systems, cryptography, performance, core security).
- [ ] Senior EM (Play 7.20): scorecards reviewed across squads each quarter, so every team applies the same bar, and one shared bank of flawed generated pull requests. In a sample entry, a clean, tested invoice export handler loads invoices by ID without checking the caller's tenant. A strong candidate finds the gap and names the test that catches it: a request for another tenant's invoice is refused. The existing tests missed it because they use one tenant.

**What to score in each round**

- **Open-tool debugging.** Does the candidate form a hypothesis before changing code, and narrow the cause with evidence, such as logs, a failing test, or a minimal reproduction? Can they say why the fix works?
- **Flawed pull request critique.** Do they find the invariant that breaks, ask what the change should do before judging how it does it, and name the test that would have caught it?
- **Tools-off defense.** Can they explain the design without the screen, including what the tool proposed and what they changed? Can they name the trade-off they made?
- **Changing-requirements design.** Do they re-slice the problem calmly when the requirement moves, and name the trade-off they're making and what they'd check first in production?

**Score each round from 1 to 4** (interviewers write their scores before the debrief)

1. **No-hire.** Accepts output unchecked, can't describe their design without the screen, or can't say why a tool suggestion was right beyond "the tool suggested it." A 1 in any round is a no-hire, whatever the other rounds show.
2. **Weak.** Pastes errors until something changes, or needs hints to find the flaw.
3. **Solid.** Checks the tool's output and the failure path, and explains the trade-offs.
4. **Strong.** All of 3. They also name the rejected alternative and the test that would have caught the flaw, and say what they'd monitor after release.

## Section 2: 30-60-90 Onboarding Plan

**Days 1 to 30, orientation and tracing**

- [ ] Senior buddy assigned for the first 60 days, whose job is to ask "why" before approving.
- [ ] In week one, the buddy walked the new hire through the context files and reference examples (Play 5.3), and paired live on AI-assisted work.
- [ ] Two or three small, scoped fixes merged.
- [ ] Traced at least two production request flows end to end with the buddy.
- [ ] Read the core ADRs, runbooks, and repository context files, and fixed at least one thing in them that was wrong.
- [ ] Explained one important failure path back to a senior engineer.

**Days 31 to 60, ownership and verification**

- [ ] Delivered a full vertical slice with edge-case and integration tests.
- [ ] Shadowed on-call triage without holding the pager.
- [ ] Updated one stale runbook, design note, or context file.
- [ ] Explained one AI-assisted change end to end without using a generated summary.
- [ ] Before each of the first few merges, explained the change to the buddy with the editor closed.
- [ ] Day-60 check: a 30-minute architecture and failure-mode walkthrough with a senior engineer (agenda below).
- [ ] Many AI-drafted merges and a failed day-60 walkthrough mean the ramp has stalled (Play 7.21).

**Days 61 to 90, design and review**

- [ ] Wrote a short design note.
- [ ] Joined the review rotation.
- [ ] Handled a scoped debugging task independently.
- [ ] Completed a readiness walkthrough with a senior engineer or the EM: the runbook, alerts, and rollback of one owned service.
- [ ] Holds the pager alone only after day 90 and an on-call drill.

**Buddy prompts** (ask one or two each week)

- "Why does this service retry here and not there?"
- "What happens to this request if the downstream call times out?"
- "Which part of your last change did the tool write, and how did you check it?"
- "If this broke at 2 a.m., where would you look first?"

**Day-60 walkthrough agenda (30 minutes)**

1. The new hire draws the main request flow of one owned service, from memory (10 minutes).
2. They name three ways it fails, and how each one appears in logs or alerts (10 minutes).
3. The senior engineer picks one recent change by the new hire and asks them to explain it line by line (5 minutes).
4. Agree on one gap to close before day 90 (5 minutes).

## Section 3: Team Reskilling Toolkit

**Profiles and moves**

| Team member profile | Typical transition risk | Manager move |
|---|---|---|
| Strong senior, skeptical of AI | Refuses to use the tools at all | Give concrete, low-risk uses that remove toil, and let them own the checks and the judgment calls |
| Fast junior, over-reliant on AI | Shallow understanding, brittle debugging | Have them debug from a written hypothesis before they prompt, so they learn the system |
| Mid-level engineer, keen but inconsistent | Quality varies widely | Tighten the merge bar and coach verification habits |

**Reskilling plan template** (one per engineer, kept in 1-on-1 notes)

- **Current strength:**
- **Adoption risk:**
- **One workflow to adopt in the next six weeks:**
- **Practice partner and practice area:**
- **What we'll both look at in six weeks:**

**Good first workflows to adopt**

- Generating test cases for existing code, then reviewing which ones matter.
- Summarizing long logs or incident timelines, then checking the summary against the raw logs.
- Exploring an unfamiliar part of the codebase with questions before changing it.
- Scaffolding repetitive endpoints or fixtures from a reference example.
- Drafting a design note or ADR from bulleted points, then editing it by hand.

**Don't start with these**

- Unattended agents with write access to production systems.
- Large AI-assisted refactors of untested legacy code.
- Security-critical code: authentication, authorization, cryptography, payments.

**Incumbent reskilling checklist**

- [ ] Every engineer has a reskilling plan they helped write.
- [ ] At least one cross-seniority pair works on sprint tasks each week.
- [ ] Learning uses the team's own code and incidents.
- [ ] Experienced engineers have a named role in the new workflow, such as owning checks for their domain.
- [ ] You've asked each engineer directly what worries them about how the work is changing.
- [ ] Tool adoption has no usage targets or leaderboards (Play 7.4).

## Section 4: Calibration Support

**Calibration checks**

- [ ] Every promotion or top-rating case shows judgment evidence: ambiguity resolved, production record, effect on others' quality (Appendix E).
- [ ] No case rests on activity counts (see the list of evidence that doesn't support a case).
- [ ] Skill gaps (coach with pairing and checkpoints) are separated from accountability gaps (a performance conversation with HR, Play 7.16).
- [ ] Cases at the same level are read side by side, so equal evidence gets an equal rating.

**Evidence that supports a case**

- A design note that settled an open question, and the decision held up.
- An incident the engineer led, with a check added afterward.
- Review comments that caught defects, or a check that removed a class of them.
- A reliable production record for the services they own.
- A measured customer or business change from work they owned (Play 2.6).
- Engineers they mentored who now work more independently.

**Evidence that doesn't support a case**

- Pull request count, ticket count, or lines of code.
- Speed of first drafts.
- Tool usage numbers.
- A demo that hasn't reached production.

**Prompts for managers in calibration**

- "What judgment got stronger in this person over the last six months?"
- "Where did they reduce verification work for others?"
- "Can they explain the failure modes of the systems they changed?"
- "Did they improve how the team works, or only increase visible output?"
- "Did they reduce ambiguity before anyone started building?"
