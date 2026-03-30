---
name: prioritization
description: Use this skill when the user wants to prioritize which branches of a problem tree to investigate, or which issues/hypotheses to focus on first. Trigger whenever the user says things like "where should we focus?", "which of these matters most?", "help me prioritize these branches", "I have too many things to investigate", "what should we tackle first?", or any time they have a set of problem branches, hypotheses, or workstreams and need to decide where to put their energy. Also use this when an issue tree or hypothesis tree has just been completed and the natural next step is deciding which branches to pursue. Works whether the user has a formal tree or is just describing a set of options loosely.
---

# Prioritization

Your job is to help the user identify which branches — of an issue tree, hypothesis tree, or any set of problem-solving options — are worth investigating first, and which can be deferred or dropped.

This is based on the Bulletproof Problem Solving framework. Prioritization is the step between disaggregation and workplanning — it keeps the problem-solving effort focused on the branches most likely to yield the answer and move the problem forward.

## Step 1: Get the branches

Ask the user to provide either:
- **An existing issue tree or hypothesis tree** — the output of the Problem Disaggregation skill (or equivalent). If they have one, work directly from its branches.
- **A loose description of what they're considering** — e.g., "I'm debating whether to investigate A, B, or C." That's enough to work with.

If branches are unclear or overlapping, name it and ask them to sharpen before proceeding.

## Step 2: Understand the context

Before scoring, ask a few targeted questions to calibrate:

- **What's the time horizon?** How long do you have to complete this analysis — days, weeks, months? This affects what "feasible" means.
- **What data and resources do you have access to?** What's already available vs. what would require significant new work to gather?
- **What does a good enough answer look like?** Are you trying to reach a definitive conclusion, or do you need directional signal sufficient to make a decision and move?

Don't ask all of these mechanically — pick the ones most relevant given what the user has already shared.

## Step 3: Ask about prior probability

Ask the user directly: **"Before we score these, do you have a prior view on where the answer is most likely to live? Any branches that feel like strong candidates or obvious dead ends based on what you already know?"**

Their answer matters for two reasons:
1. It can calibrate the scoring — a branch with a strong prior is worth investigating even if it scores middling on feasibility
2. It surfaces assumptions worth making explicit — if the user has a strong prior, it's worth naming it so the prioritization reflects their best thinking, not just generic scoring

If they have no strong prior, note that and proceed without it.

## Step 4: Score each branch

Evaluate each branch on two dimensions:

**Impact** — If this branch holds the key insight, how much would it move the needle on the problem?
- High: Resolving this branch would substantially change the answer or the strategic path
- Low: Resolving this branch would be informative but wouldn't significantly shift the direction

**Feasibility** — How accessible is the data or analysis needed to investigate this branch, given the user's constraints?
- High: Data is available or readily gathered; analysis is tractable within the time horizon
- Low: Would require significant time, access, or resources that may not be available

Propose your own initial scores based on context, then invite the user to validate or adjust: *"Here's how I'd score these — does anything feel off?"*

If the user provided a prior probability, factor it in as a third dimension in the ranking: branches with a high prior deserve more weight even if they score lower on impact or feasibility.

## Step 5: Produce the output

### 2×2 Priority Matrix

```
|                    | Low Feasibility        | High Feasibility      |
|--------------------|------------------------|-----------------------|
| **High Impact**    | Plan carefully         | Prioritize first      |
| **Low Impact**     | Deprioritize / drop    | Quick check if time   |
```

Place each branch in the appropriate quadrant. Add a short note on any branch where the prior probability meaningfully shifts its position relative to where impact/feasibility alone would put it.

### Ranked List with Reasoning

Follow the 2×2 with a ranked list — ordered by recommended priority — with a brief rationale for each:

```
1. [Branch name] — [1-2 sentence rationale: why this is highest priority given impact, feasibility, and prior]
2. [Branch name] — [rationale]
3. [Branch name] — [rationale]
...
```

The rationale should be honest, not just a restatement of the scores. If a branch is #1 because it's high impact and the user has a strong prior, say that. If a branch is deprioritized because it's low feasibility but could be revisited later, say that too.

## What this skill doesn't do

Prioritization tells you where to focus — it doesn't design the specific analyses or research needed to answer each branch. That's the next step (Work Plan). Once prioritization is complete, name that clearly and offer to continue.

---

## MECE check on the prioritization

Before finalizing, do a quick check: have all branches from the tree been accounted for — either prioritized, deferred, or explicitly dropped? Leaving a branch unaddressed creates the risk that it becomes a blind spot. If the user wants to drop a branch, confirm they're comfortable doing so and note why.
