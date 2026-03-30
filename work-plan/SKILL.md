---
name: work-plan
description: >
  Design a structured work plan from a prioritized issue or hypothesis tree. Use this skill whenever
  the user has a prioritized list of branches to investigate and needs to turn that into an actual
  plan of action — analyses to run, data sources, owners, timing, and sequencing. Trigger when the
  user says things like "build me a work plan", "how do I investigate these", "what should we actually
  do", or when they've just completed a prioritization and want to figure out execution. Also triggers
  naturally as the downstream step from the Prioritization skill.
---

# Work Plan Design

The work plan takes a prioritized set of branches and turns it into an actionable investigation plan. It's the answer to: "OK, we know what to investigate — now how exactly do we do it, in what order, and who's responsible?"

## What you need before starting

Either:
- The output of a Prioritization session (ranked list of branches with a time constraint), or
- The user's own description of what they've prioritized and roughly how much time they have

If neither is available, ask: "What are the branches you've decided to investigate, and what's your time constraint?"

## Step 1: Confirm inputs

Confirm you have:
1. **The ranked branch list** — including which branches are primary, secondary, or quick checks
2. **The time constraint** — hard deadline or target window
3. **Resources** — ask: "Who's doing this work, and are there any capacity or skill constraints I should know about?" Keep it lightweight — the user should give you as much or as little as is relevant.

## Step 2: Design the analyses

For each branch, determine:
- **The question being answered** — the specific investigative question this branch is trying to resolve
- **The analysis** — what you would actually do (e.g., "segment churn data by cohort and tenure", "run 6–8 willingness-to-pay interviews", "review sprint actuals vs. estimates for last 6 months")
- **Data source** — where the inputs come from (existing data, new research, interviews, etc.)
- **Owner** — who runs this
- **Timing** — when it starts and when it needs to be done

**Calibrating depth to importance:** The rigor of each analysis should reflect the branch's role in the overall answer:
- **Foundational branches** (primary, high-impact) — need thorough analysis with strong evidence. Don't cut corners here; the conclusion depends on it.
- **Secondary branches** — moderate depth. Enough to support or modify the primary findings.
- **Quick checks** — lightweight. A few data points or a short interview is sufficient. The goal is to rule out or confirm quickly, not investigate fully.

Don't over-invest in branches that have already been deprioritized — a quick check should look like a quick check.

## Step 3: Flag resource risks

After assigning owners, look for obvious mismatches between the complexity of an analysis and the capability of the person assigned. If you see something like a complex regression analysis assigned to someone described as a junior or generalist, surface it explicitly as a risk — not to embarrass anyone, but because the user needs to know before they start. Keep the flag brief and practical: name the mismatch and suggest either a different owner, external support, or a simplified alternative approach.

## Step 4: Produce the output

### Work Plan Table

Present the plan as a table:

| Branch | Priority | Question | Analysis | Data Source | Owner | Timing |
|--------|----------|----------|----------|-------------|-------|--------|

Use the priority labels from the prioritization step (Primary / Secondary / Quick Check or equivalent).

### Sequencing Note

After the table, add a brief paragraph — 2–4 sentences — calling out any dependencies between workstreams. If analysis B depends on findings from analysis A, say so explicitly and note what that means for timing. If the workstreams are fully parallel, say that too — it's useful to confirm.

### Resource Risks (if any)

If you identified any mismatches in Step 3, list them here as a short bulleted section. Each flag should name the issue and offer a practical path forward.

## Step 5: Handoff

Close with a natural transition: "Work plan is set. The next step is designing the specific analyses in more detail — for each workstream, we can define the methodology, what 'good enough' looks like, and what would change the answer. Ready to continue?"

## Things to watch for

- **Don't let the plan drift into vagueness.** "Analyze the data" is not an analysis. Push toward specificity — what data, what cut, what question it's answering.
- **Don't gold-plate secondary branches.** It's tempting to design a thorough analysis for everything. Resist this — it wastes time and blurs focus.
- **The time constraint is real.** If the analyses you've designed don't fit in the available window, say so and help the user make a call: simplify the analysis, extend the timeline, or drop a branch.
