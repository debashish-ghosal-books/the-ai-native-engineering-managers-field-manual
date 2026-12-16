# AI-Native Team Maturity Assessment

From *The AI-Native Engineering Manager's Field Manual*, Appendix H.

Use this in your first week to place your team before you change anything, and again at day 90. Score each area from 1 to 4 with the team's tech lead or a senior engineer, using the evidence listed below the table. See the Transition Baseline (0.4 and 0.7), Chapter 1, and Chapter 8.

| Area | 1 (not at all) | 2 (started) | 3 (mostly) | 4 (fully, and it holds) | Score |
|---|---|---|---|---|---|
| **Approved tool boundaries** | Tools unapproved or used unofficially, or no written data boundary | Approved tools, a written data boundary, and an owner for exceptions | Boundary taught to the team and checked in review | Boundary enforced in tooling, reviewed as vendors change | |
| **Context quality** | Knowledge lives in people's heads | Some docs, mostly stale | Context files current and owned | Context updated in the same pull request as the code, checked after tool upgrades | |
| **Review quality and queue health** | Reviews wait days, or get skimmed | Queues tracked, size not managed | Size ceiling and author notes in place | Mechanical checks automated, human review on invariants | |
| **Verification depth** | Happy-path tests only | Some failure-mode tests | Failure-mode and contract checks required | Gates proven to fail, zero-test runs fail the build | |
| **Release readiness discipline** | Demos set dates | Readiness discussed late | Readiness gap list with every demo | Smallest safe scope agreed before dates are set | |
| **Incident learning** | Incidents finish with "be more careful" | Postmortems written, few actions | Every postmortem adds a check | AI-assisted incidents traced through logs and tool records, checks added | |
| **Role expectations and calibration** | Output volume drives ratings | Judgment mentioned, not evidenced | Rubric includes judgment and verification | Ladder updated, calibration rejects volume-based cases | |
| **Cross-functional alignment** | Partners hear about AI workflows late | Partners informed case by case | Agreed working model with Product and Security | Agreements with Security, Legal, Finance, HR, and Platform, reviewed each quarter | |
| **Pilot discipline and ownership** | Pilots start ad hoc and never end | Pilots have owners | Charters with baselines and kill criteria | A capped portfolio, with stopped pilots published | |

**Evidence to bring**

| Area | Evidence |
|---|---|
| Approved tool boundaries | Approved list, one-page boundary |
| Context quality | Context file owners and update dates |
| Review quality and queue health | A month of queue age and pull request sizes |
| Verification depth | CI configuration, when each gate last failed on purpose |
| Release readiness discipline | Last three demos and their gap lists |
| Incident learning | Last three postmortems and their new checks |
| Role expectations and calibration | Rubric and the last calibration cases |
| Cross-functional alignment | Written partner agreements |
| Pilot discipline and ownership | Charters and decision logs |

## Scoring

Your stage is your lowest single score minus one. The Quick Self-Assessment in the Transition Baseline (0.7) uses the same scale and rule, with one statement per area. If the two give different stages, take the lower one.

| Lowest single score | Stage | What it usually means |
|---|---|---|
| 1 | **0. Traditional** | AI use is blocked or unofficial. Start with tool approval and the data boundary. |
| 2 | **1. Tool-assisted** | People use the tools, but the team's habits haven't changed. Start with review, slicing, and verification. |
| 3 | **2. Workflow-assisted** | Habits are changing, unevenly. Standardize the minimum guardrails and role expectations. |
| 4 in every area | **3. AI-native** | The operating model has changed. Keep the human decision at each gate (Play 2.9). |

A team that averages 3.1 but scores 1 on approved tool boundaries is at Stage 0 until the boundary exists. The weakest area is also the first thing to fix. Track the average of the nine scores across assessments too, because it shows progress inside a stage before the stage moves.

These cut points are a rough guide for starting the conversation, and no study backs them. Record your scores, and compare them with your own scores at day 90 rather than with other teams.

## Pick the Next Habit to Change

Write down the operating habit you'll change next, name an owner, and check it in four weeks.
