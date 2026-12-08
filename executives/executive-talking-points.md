# Executive Alignment, Funding & Pushback Playbook

From *The AI-Native Engineering Manager's Field Manual*, Appendix G.

Use these in quarterly business reviews, headcount reviews, and roadmap syncs to keep executive conversations on outcomes and delivery risk. See Chapters 7 and 9.

Numbers in brackets are placeholders. Replace them with your own measured figures, and never quote a number you can't show.

## 1. Defending Headcount

**Talking points**

- In *The Mythical Man-Month* (1975), Fred Brooks's rule of thumb gave coding about one-sixth of a project's schedule, with the rest for planning and testing. Faster drafting shrinks that slice and leaves architecture, cross-team integration, security validation, and customer understanding as they were.
- Set each request against work the existing squads took on without new hires, such as maintenance growth, with the measured change and the date it started.
- Tie every role to a bottleneck or a new bet: the revenue-blocking reliability gap, compliance deadline, or new product line the role covers.

**Questions and answers**

- **"If AI makes engineers twice as fast, why do you need more people?"**

  > "Since [date], our maintenance and test-hardening load grew [X] percent with flat headcount, and over the same period we adopted [workflow]. This request staffs [new initiative] and removes a single-point-of-failure risk that's blocking [enterprise deals / a compliance date]."

- **"Can't we freeze backfills and let agents cover the gap?"**

  > "Agents draft code, but each service still needs people who own it and carry its pager. Leaving a core service understaffed moves the verification load onto the remaining seniors, which slows cross-team delivery and raises outage risk on critical paths."

## 2. Prototype Versus Production Timeframes

**Talking points**

- An afternoon prototype shows that a workflow makes sense for one user on the happy path. Before customers rely on it, production needs permissions, safe data migration, error recovery, load handling, telemetry, and rollback.
- Celebrate fast prototypes that stop you from building the wrong thing, and set production dates from the integration and verification work still to do.
- Before anyone sets a date, pair every demo with its readiness gap list (Appendix B), so nobody mistakes a working UI for shippable software.

**Questions and answers**

- **"We saw a working prototype on Tuesday. Why does launch take three more weeks?"**

  > "The prototype shows the flow hangs together. Before real customer traffic and sensitive data go through it, we need authorization checks, retries, monitoring, and edge-case tests. We can ship a tight first version in [N] weeks, based on how long our last three launches of this size took, if the non-essential cases move to the next release."

- **"Why didn't faster code generation halve the timeline?"**

  > "Drafting the code dropped from [four days] to [one]. The rest of the time goes to integration across services, security validation, and automated testing."

## 3. Reporting Outcomes Instead of AI Activity

**Talking points**

- Suggestion acceptance rates and line counts rise even when nothing of value shipped, so don't lead with code volume or seat usage. If leadership wants adoption numbers, show them below the scorecard as operational data.
- Report the Outcome and Flow Scorecard (Play 9.5) on one page, in the same layout every month, including the bad months.

| Measure | Definition and data source | Baseline | This period | Owner |
|------------|------------------------------|-------|-------|------|
| End-to-end lead time | Accepted problem statement to the customer signal named in the spec, as the median and 85th percentile by work type (Appendix L). DORA's lead time for changes covers only commit to production, and DORA benchmarks use that shorter span. Compare this one with your own baseline. Source: [tracker] | [X days] | [Y days] | [Name] |
| Change failure rate and recovery time | Share of deploys that cause a regression, rollback, or customer-facing incident, and the median time to restore service after one of those failures, leaving out outages no deploy caused. Show rework rate (Appendix L) beside it. Source: [deploy log, incident tracker] | [X percent, Y hours] | [ ] | [Name] |
| Roadmap predictability | Share of committed deliverables shipped on the date promised. Source: [roadmap] | [ ] | [ ] | [Name] |
| Structural leverage | One unit, such as [legacy modules retired, toil hours removed a month, or CI minutes per run], used for the whole quarter so you can show a trend. Source: [ ] | [ ] | [ ] | [Name] |

Below the table, add two short blocks. "What changed this period" lists staffing, work mix, incidents, or tool changes that could explain a move. "Usage" lists seats, active users, and pilots running. Use it only to find who's blocked, never as a target.

**Questions and answers**

- **"What percentage of our code is AI-generated, and what's the return?"**

  > "[N] percent of engineers used the tools last week, which shows who's blocked. The share of generated code doesn't show value and can hide rework, so the return shows up in lead time and defects. For [work type], median end-to-end lead time went from [X] to [Y] days against the same quarter last year, and the 85th percentile from [A] to [B]. Escaped defects went from [C] to [D] a month, and change failure rate [held at / moved to] [Z] percent. Over the same period, [staffing or the work mix] changed, and I'll show you how much of the move that explains."

  Without a year of baseline, compare with a squad outside the pilot, and say so.

- **"How do we know teams are using the new workflows well?"**

  > "We look for shorter lead time with stable quality. Where a team's lead time is flat, we map where its work waits to see whether the bottleneck is review queue age or slow CI, and we fix that constraint."

## 4. Funding Bets and Saying No

**Talking points**

- A number reconstructed from memory gets argued over, so write down today's number for whatever you claim you'll improve, even a rough one, before the work starts.
- Name who acts when each metric moves. For a Senior EM, the owner is usually a Line EM.
- Count the whole cost: build, run, support, security, migration, and eventual retirement. Include the cost of not doing the work, such as incident hours or manual toil, which can be the largest number in the case.
- Agree on kill criteria (Appendix I) with the sponsor before the pilot starts. A later decision to stop then rests on terms the sponsor already accepted.

**Questions and answers**

- **"Why did AI costs go up this quarter?"**

  > "Here's cost per completed task against the old process, broken down by team and by workflow, with retries shown separately. The rise comes from [cause: more usage, agent retries, idle seats, a price change, or running both systems in parallel]. Spend is capped at [cap]. If cost per completed task is still above the old process by [date], we stop or change the workflow."

- **"Can we extend the pilot another quarter?"**

  > "It met [some] of its criteria, but not the adoption path we agreed on up front. Another quarter means [run cost], part of a developer, and another security review. If the target team commits to the workflow change, we'll bring it back with a new date."

- **"This stat says most teams have the problem. Can we use it?"**

  > "Let's trace it to the primary source and find the denominator first, and keep it out of the deck until we have both."

## 5. Questions to Ask Executives Back

Ask one of these when an executive pushes for speed or scope.

- "Which current commitment should this pilot displace?"
- "Who will own this workflow in production if the pilot succeeds?"
- "Which customer signal has to move for this to count as success, beyond the demo?"
- "If the tools speed up coding, which review or release step are we choosing not to compress?"
- "Which kill criterion in the charter would make you stop the pilot?"

> **Don't say this**
>
> - "Everyone is using it, so we should too."
> - "It will probably make us twice as fast."
> - "The prototype is basically done."
> - "We need headcount because the backlog is big."
>
> Each makes a claim you have no number for. Give the baseline and the measured change, or the readiness gap list.
