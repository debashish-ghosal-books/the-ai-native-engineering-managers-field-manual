# Definition of Done & Pre-Merge Guardrail Checklist

From *The AI-Native Engineering Manager's Field Manual*, Appendix B.

In AI-assisted work, a change is done when it's verified, the author can explain it, and it's safe to merge. Happy-path tests can pass while failure handling is missing.

Put the author note and the author checklist in your pull request template, and the machine checks on your enforcement map (Play 5.8), so authors tick only what a person has to judge. See Chapters 3 and 5.

**Agent plan** (before a large agent task starts, in the pull request description). The reviewer rejects it if a line is missing (Play 3.10).

- [ ] Which files change, and which must not.
- [ ] What it assumes about code it hasn't read.
- [ ] Whether data, schemas, public APIs, or configuration move.
- [ ] Which command proves it works.
- [ ] How to undo it.

**Author note** (top of the pull request description, Play 3.8)

- **What changed:**
- **How I tested the edge cases and failure modes:**
- **What risk remains, including any check skipped or loosened:**

**Checked by machines** (nobody ticks these)

| Rule | Enforced by |
|---|---|
| A merge to a protected branch needs passing required checks and a named person's approval | Branch protection |
| CI posts the commands, test counts, and exit codes, and a run of zero tests fails | CI |
| A pull request over about 300 changed lines, not counting lockfiles and generated files, gets a size flag | CI |
| Every new dependency is on the allowlist and has a checked license | CI allowlist and license check (Play 5.5) |
| An AI reviewer runs in its own session, without the author's reasoning | Review setup (Appendix C, Part 3) |

**Author checklist, before asking for review**

- [ ] **Problem fit and scope.** The change matches the problem statement, acceptance criteria, and non-goals. It's one logical change, a behavior change or a refactor, with no unasked cleanups such as renames or reformatting. Any behavior beyond the acceptance criteria needs sign-off. I split a change with a size flag, or run a 10-minute walkthrough before review. Mechanical changes with no behavior change, such as a framework upgrade, can exceed the ceiling in their own pull request (Play 3.7).
- [ ] **Understanding and context.** I can explain every changed module, dependency, and trade-off without a generated summary, and I removed helpers and abstractions no current requirement needs. I recorded any changed interface, invariant, or workflow in this pull request. It's in the README or the assistant rule file, or in a new ADR. I also deleted scratch and milestone plan files.
- [ ] **Edge cases and failure modes.** I tested invalid inputs, timeouts, retried and concurrent requests, permission boundaries, and empty or null states. I wrote the failure-path tests from the spec, in a separate session or by another person, and a test fails if the new behavior breaks.
- [ ] **Generated-code traps.** No calls to APIs that don't exist or are deprecated, no exceptions swallowed by broad catch blocks, and no test that mocks out the thing it tests. Auth and tenant checks hold on error and edge paths. Every new dependency exists and is the exact package I meant (Play 6.10).
- [ ] **Ready to run.** A new code path has alerts for the failures that matter, a reviewed dashboard, a runbook entry (symptom, read-only diagnostics, blast radius, mitigation), and a flag or a written rollback (Play 4.1). A partial slice merges behind a flag and links its readiness gap list, and the product owner has seen it. A prototype doesn't merge (Play 2.1).
- [ ] **Migrations** (when the change has them). Schema and data changes use expand-and-contract, each step works with the app version now deployed, and destructive steps such as dropping a column go out in their own release after a soak period. I tested locks on production-sized data, and a down-migration exists wherever the step can be reversed.

**Before merging to a protected branch** (the reviewer)

- [ ] A human reviewer checked the invariants, such as authorization and data correctness.
- [ ] A named person has accepted each open risk in writing.
- [ ] Release or rollout notes are updated if operators or stakeholders need them.

## Readiness Gap List

Bring it to every demo, and keep it on the ticket of any partial slice (Plays 3.3 and 9.1). Add one row for each item that stands between the demo and customer-ready software.

| Item | Why it blocks customers | Owner | Estimate | Can it wait? |
|---|---|---|---|---|
| Authentication and permissions | | | | |
| Data migration safety | | | | |
| Error recovery | | | | |
| Load handling | | | | |
| Observability | | | | |
| Rollout controls | | | | |
| [Other] | | | | |
