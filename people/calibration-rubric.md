# Calibration Rubric for AI-Assisted Engineering Work

From *The AI-Native Engineering Manager's Field Manual*, Appendix E.

Use this in reviews and promotion calibration to judge what an engineer's work changed for the team and the system. Agree on its use with HR before the cycle starts. The "Misleading signal" column lists signals that look like performance and aren't. Read it before the rest of the row. See Chapter 7.

| Dimension | Misleading signal to ignore | Below expectations | Meets expectations | Exceeds expectations |
|---|---|---|---|---|
| Problem framing | Starts fast, opens many tickets | Starts coding or prompting on vague specs, misses edge cases, and creates rework. | Clarifies requirements, edge cases, and non-goals first, and slices work cleanly. | Turns high ambiguity into a clear spec that lets others start without asking. |
| Verification rigor | High pull request count, fast merges | Ships oversized or unchecked diffs and relies on reviewers to catch basic bugs or security flaws. | Tests happy paths and failure modes, and owns verification of their own changes. | Removes whole classes of defects with tests, strict types, and CI gates that other engineers adopt. |
| Debugging and incident ownership | Closes incident tickets quickly | Can't explain how shipped code fails, and in incidents acts on a tool's answer to a pasted stack trace without testing it as a hypothesis. | Understands owned services well and diagnoses production issues methodically. | Leads complex incident triage, adds the check that prevents a repeat, and automates the manual step that paged the team. |
| Review quality | Many approvals, fast turnaround | Rubber-stamps reviews, or comments only on style. | Gives thorough, timely reviews that check invariants and failure paths. | Turns repeated review findings into automated checks, and teaches others what to look for. |
| Architectural judgment | Large features delivered alone | Adds speculative abstractions or diverging patterns. | Follows the reference patterns and keeps changes inside clear boundaries. | Retires duplicate patterns and sets boundaries other teams build on. |
| AI workflow judgment | High tool usage | Accepts tool output without checking it, or lets routine work they own fall behind. | Uses tools for scaffolding, tests, and exploration, and checks the output before review. | Knows when not to use the tool, and improves the team's context files, such as fixing the rule file that sent the tool to a deprecated module. |
| Peer leverage and mentoring | Answers lots of questions in chat | Hoards context, or resists workflows in ways that slow others. | Shares useful workflows and unblocks teammates. | Grows other engineers' judgment through pairing and code walkthroughs. |
| Cross-team or system leverage | Visible in many meetings | Optimizes their own team's speed at the cost of shared systems. | Coordinates cleanly on shared code and contracts. | Raises team or org throughput through shared tooling and guardrails that other teams adopt. |
| Delivered outcomes | Features shipped, demos given | Releases work without checking its effect on customers. | Checks the customer signal named in the spec (Play 2.6). | Moved a measured customer or business result, and can show the before and after. |

A starting rule to agree with HR: the overall rating is the level most rows support, and a Below in any row rules out an overall Exceeds.

## Evidence by Level

What changes at each level when the work is AI-assisted. Use it with the rubric above when you recalibrate the ladder (Play 7.14). Judge promotion readiness here, apart from the rating, by evidence of the next level's signal.

| Level | Pre-AI signal (keep) | AI-native signal (add to it) |
|---|---|---|
| Junior | Delivers scoped tasks reliably, with guidance | Explains and debugs what they merge, frames the problem first, writes the failure-path test without being asked |
| Mid-level | Owns features of moderate scope with little guidance | Keeps pull requests small and verified, and checks generated output before review |
| Senior | Owns features end to end, strong reviewer | Owns verification for a domain, slices work for review, turns repeated feedback into checks |
| Staff | Designs systems, sets technical direction | Designs guardrails and paved roads that make many teams' AI-assisted work safe, leads hard incidents across teams |
| EM | Delivers the roadmap, grows the team | Runs a review and context system that holds quality as volume grows, coaches judgment |
| Senior EM | Scales delivery across teams | Sets org-wide boundaries and metrics, moves teams through adoption stages without losing people |

## Sound AI Leverage Versus AI Dependence

| Sound leverage | Dependence without understanding |
|---|---|
| Uses the tool to go faster on work they could do by hand | Uses the tool for work they couldn't explain or debug |
| Reads and questions the output before review | Treats passing tests as proof the output is right |
| Owns the design and failure tests on the risky parts, and uses vetted libraries for cryptography | Lets the tool design and test the risky parts too |

## Evidence Prompts

Rate each row from evidence in the work. The calibration prompts, and the evidence that can and can't carry a case, are in Appendix D, Section 4.
