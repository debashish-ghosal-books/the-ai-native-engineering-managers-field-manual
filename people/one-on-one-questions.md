# 1-on-1 Coaching Question Bank

From *The AI-Native Engineering Manager's Field Manual*, Appendix F.

Status updates belong in the tracker. Use live 1-on-1 time to understand how people think, find hidden verification work, protect focus, and calibrate judgment. Pick two or three questions per session, and follow the answer wherever it goes. See Chapters 1 and 7.

## For Individual Contributors (Mid-Level, Senior, and Staff)

Focus: context quality, review load, architecture decisions, and workflow friction.

**Mental models and system risk**

- "Which part of our codebase still feels like a black box to you, or feels fragile whenever anyone touches it?"
- "What technical risk or hidden edge case in this sprint is nobody talking about yet?"
- "Which generated change surprised you this sprint, and what had it assumed?"

**Verification and review capacity**

- "Which pull requests took the longest to review this sprint, and what made them hard to verify?"
- "Are you getting pulled into cleaning up other people's diffs? How is that affecting your own design work?"
- "Which review comment do you keep leaving that we should turn into a lint rule or CI check next sprint?"

**Workflow and context**

- "Where did AI tools save you time this week, and where did they send you down a rabbit hole?"
- "Where are our docs, reference examples, or assistant rule files misleading people or coding assistants right now?"
- "Do you get enough uninterrupted time for debugging and design, or are meetings and reviews breaking up your week?"

## For Engineers Adapting to AI Workflows

Focus: how the tools are changing their skills, at any level.

- "Where are AI tools making you sharper, and where are they making you lazier?"
- "Which recent change did you understand least deeply after it merged?"
- "What part of your work still needs more first-principles practice?"
- "What worries you about how the work is changing?"

## For Junior Engineers

Focus: debugging fundamentals and working from a hypothesis before reaching for a tool.

**Hypothesis and debugging**

- "Before you run a tool or paste an error on your current task, what's your hypothesis for why it's failing?"
- "Walk me through a bug you fixed this week. How did you narrow down the cause?"
- "Which code you merged this month would you least want to debug on a 2 a.m. page?"

**Understanding and ownership**

- "What happens in your latest pull request if the upstream service times out or returns malformed data?"
- "Which pattern in our system did you use recently that you'd like to understand more deeply?"
- "How do you check edge cases and failure paths before you open a pull request?"

**Pace and mentoring**

- "Do you feel your fundamentals are growing right now, or is fast ticket work crowding out learning?"
- "When a requirement is ambiguous, how do you pin down the boundaries before you ask a tool for code?"

## For Line EMs (Senior EM Use)

Focus: the four shifts (Baseline 0.3), review bottlenecks, team calibration, and support from you.

**Operating rhythm and the identity shift**

- "Which hours this week go to work only you can do, and which status or coordination work can you drop?"
- "What worries you about leading this change?" (Play 8.15)

**Squad flow and hidden debt**

- "Where is work waiting right now: specs, implementation, review, CI, or release? Where does rework start, and which stage did you change this month?" (Play 2.14)
- "Which engineer is carrying the heaviest review or cleanup load without saying so?"
- "Is anyone shipping fast on the surface while building up rework or shallow understanding underneath?"
- "How are you protecting debugging and design practice for your junior engineers?"

**Boundaries and stakeholders**

- "Can you show me your team's one-page data boundary?" (Play 6.17)
- "Where is Product or a stakeholder reading a demo as a launch date?"
- "What calibration clarity or executive backing do you need from me to hold the quality bar?"

## For Every EM (Self-Check)

Focus: whether the manager has changed their own operating model.

- "Which old habit from Baseline 0.3 do you still fall back on?"
- "What part of your week still rewards activity instead of judgment?"
- "Which team norm needs to change before tool usage grows any further?"
- "Where is your team on the maturity map, and what's the next habit to change?"

## Quick Coaching Triage

| What you notice in the 1-on-1 | Pivot to |
|---|---|
| The engineer recites closed tickets | "Which of those had the trickiest failure mode, and how did you verify it?" |
| A junior engineer reads an AI summary of their pull request | "Close the summary. Trace the data flow and error path for me on the whiteboard." |
| A senior engineer sounds cynical about review quality | "Show me the last two pull requests that frustrated you. Let's turn those misses into CI gates and team standards." |
| A Line EM talks only about burn-down and dates | "Step back from the board. Who is overloaded in review, and where is spec ambiguity causing rework?" |
