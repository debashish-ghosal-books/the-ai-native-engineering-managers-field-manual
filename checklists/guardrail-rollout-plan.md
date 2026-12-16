# Guardrail Rollout Plan for Teams Becoming AI-Native

From *The AI-Native Engineering Manager's Field Manual*, Appendix C.

Use this when you add automated gates, reference examples, and repository context rules to a squad or across an org. Work through the parts in order. Do Part 1 before any team broadens AI use. Give each open item an owner, due date, and status in the team's tracker. See Chapter 5 for minimum guardrails by adoption stage, and Chapter 6 for boundary tiers and policy plays.

**Before you start**

- [ ] List the top three recurring architecture or quality problems from the last 20 pull requests and recent incidents.
- [ ] List every repository context file (the README, CONTRIBUTING.md, ADRs, runbooks, and assistant rule files such as AGENTS.md) and name an owner for each.
- [ ] Place the team on the maturity map (Transition Baseline 0.4, or Appendix H).

## Part 1: Minimum Guardrails

**Approval layer: tools, models, and data** (Stage 0. The Senior EM owns it with Security.)

- [ ] The approved tools and models are listed on one page. Each entry gives the tool, account type, model versions, allowed data classes (see the sample boundary in Chapter 6), allowed actions (read, write, or execute), owner, and review date.
- [ ] A written data boundary says which code, customer data, and secrets may go to which tools. Fill in the three tiers on one page (Chapter 6):

| Tier | Our examples | Approver | Review date |
|---|---|---|---|
| Generally fine | Tests for internal code, approved assistant | None, normal review | |
| Needs approval | Summaries of logs with customer data | | |
| Not allowed | Secrets or production keys, any tool | No exceptions at team level | |

- [ ] Before a new AI tool or model enters a pilot, the review has answered (Play 6.13): Where do our code and data go, and where are they processed? Are prompts kept, even for abuse monitoring, or used for training? What can the tool read, write, execute, install, or reach on the network, and can we narrow that? Where do its credentials live? Can we audit it and turn it off quickly? Who owns it here, and what does it cost per completed task?

> **A sample review**, for a coding assistant on a company account. Replace it with your vendor's answers. Code and prompts are processed in [region]. Prompts are kept [30] days for abuse monitoring and never used for training. It reads and writes in the repository and runs tests, and it can't install packages or reach the network. Credentials live in the secrets manager. Admins can audit use and turn it off. Owner: [Senior EM]. Review: [date].

- [ ] Secrets live in a secrets manager, and agents run without production credentials. Exclusion rules keep environment files and customer logs out of assistant context, as an extra layer only (Play 6.1). Line EM.
- [ ] Where the org runs a model gateway, model and connector traffic goes through it with short-lived tokens, not personal keys in local configuration files (Plays 6.8, 6.16). Security and Platform.

**Repository basics** (Stage 1. The Line EM owns these.)

- [ ] The main branch is protected against direct pushes.
- [ ] CI is required before merge.
- [ ] Unit, integration, or contract checks run, as appropriate for the service.
- [ ] Dependency scanning runs in CI. Secret scanning runs in CI and as push protection, with a pre-commit hook as an early warning, and any secret it finds is rotated.
- [ ] The pull request template asks for an author note and evidence of verification (Appendix B).

## Part 2: Standard Team Guardrails

Add these as the team's workflow starts to change (Stage 2).

**Gates**

- [ ] Every review comment repeated twice has become a lint rule or CI check.
- [ ] Each service boundary validates payloads and enforces types and authorization.
- [ ] Gates that flood false positives are tuned or dropped.
- [ ] Someone has broken each gate on purpose once and watched it go red, and a known-bad input runs against it on a schedule.
- [ ] A test run that executes zero tests fails the build.
- [ ] Every red check has an owner and an explanation within a week, or it is fixed, quarantined with a date, or removed. Every merge past a red check is logged.
- [ ] Every must-hold rule, such as no secrets or approved dependencies only, is enforced by a required CI check or branch protection, never by a context file or local hook alone. Each one is on the enforcement map (Play 5.8):

| Rule | Where it's enforced | Who builds it | Who owns it |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |

**Reference examples and context**

- [ ] One reference example per recurring pattern, linked from the repository's context files.
- [ ] Delete deprecated examples and dead code from active directories at the Friday context update (Chapter 1).
- [ ] Change context files only through pull request review, cut any rule a check now enforces, and check them after each major tool or model upgrade.
- [ ] A written policy says where AI tools may read, write, or execute in this repository.
- [ ] Observability examples (structured logs, correlation IDs, standard metric names, redaction of secrets and personal data) sit in the context file and the service templates (Play 4.13).

> **A sample rule file** for the coding assistant on a payments service, kept in AGENTS.md or whichever file your tool reads. Replace it with your own. Owner: [tech lead]. Last reviewed: [date].
>
> - New handlers follow payments/charges. Don't copy legacy/billing, which is deprecated.
> - Name handlers verb first, such as CreateRefund.
> - Change only the lines the ticket needs, with no renames or reformatting elsewhere.
> - Log through the structured logger with a correlation ID, as payments/charges does.
> - Don't edit tests, lint settings, or CI configuration to make a check pass. Stop and say which check fails.
> - Run make test-payments before you report done. The report shows the command, the test count, and the exit code.
> - Delete plan and scratch files before you open the pull request.
>
> It has no rule on secrets or dependencies, because CI enforces those (Play 5.8).

**Legacy and refactoring**

- [ ] Characterization tests pin current behavior before any AI-assisted refactor of legacy code.
- [ ] Critical paths (billing, auth, data migration) are refactored in small, tested slices only.

## Part 3: Advanced and Agentic Guardrails

Add these at Stage 3, and at any stage before an agent first gets write access, runs unattended, or touches sensitive data.

**AI review setup**

- [ ] An AI reviewer runs in a separate session from the author. It gets the requirements, the diff, and the tests, never the author's reasoning or an earlier verdict (Play 5.10).

**Before an agent gets write access or runs unattended**

- [ ] It runs in its own environment with its own credentials and the least access it needs.
- [ ] Every tool call and action is logged, so a person can review it later.
- [ ] Someone can stop a run mid-action, and a drill has tested it.
- [ ] Each action can be rolled back or its damage contained. Actions with no clean undo, such as a charge or a sent email, need human approval.
- [ ] Every unattended run has limits on retries, run time, and cost.
- [ ] A named person gets paged for it.
- [ ] Does it combine access to private data, exposure to untrusted content, and a way to send data out (Simon Willison's lethal trifecta)? If yes, remove one of the three.
- [ ] Each AI tool and agent has a dashboard of latency, cost, error rate, and success rate (share of runs whose output merged without rework).
- [ ] A written, tested fallback lets the team triage an incident and deploy a hotfix with the assistant down.
- [ ] When a service's error budget is gone, unattended agent runs that open pull requests on it stop until the budget recovers (Play 4.14).
- [ ] Pin model versions where the vendor allows it, and otherwise track the vendor's change notices. Put retirement dates on the release calendar, and rerun the team's evals before any version switch (Play 9.7).

## Part 4: Org Sign-Off Model

Adjust the owner names to your org, then publish the table.

| Guardrail type | Typical owner | Consulted |
|---|---|---|
| Repository rules and review policy | Tech lead or Line EM | Senior engineers |
| CI checks and enforcement | Platform or the owning team | Line EM |
| Data and model policy | Senior EM with Security | Platform, plus Privacy or Legal for regulated data |
| Generated code and vendor terms | Legal | Senior EM, Procurement |
| Tool purchase | Procurement | Security |
| Unattended-run controls | Platform and Security | Senior EM |
| Exceptions | Senior EM or director | Security, Platform |

**Org level (Senior EM)**

- [ ] Starter templates come with auth, telemetry, rate limiting, health checks, and CI gates (Play 5.11).
- [ ] Shared CI runs secret scanning, dependency vulnerability checks, and data-boundary rules.
- [ ] Each squad reserves steady hardening capacity from the foundations bucket (Plays 5.15, 9.8).
- [ ] A cross-squad drift review runs each quarter and looks for clone drift (Play 5.12).
- [ ] The org's own version of Parts 1 and 3 is published.
- [ ] Exception rules say who grants one, for how long, and how it's reviewed. A tool exception ends when the vendor changes the model, subprocessors, or retention terms (Play 6.12).

A sample row for the exception register:

| Team | Exception | Granted by | Ends |
|---|---|---|---|
| [Payments] | [Assistant] may summarize logs with masked card data | [Senior EM], with Security | [Date], or when the vendor changes the model, subprocessors, or retention terms |
