---
name: problem-disaggregation
description: Use this skill when the user wants to break a problem down into its component parts, map out the possible causes or levers, or structure their thinking before solving. Trigger whenever the user says things like "help me break this down", "what are the key issues here", "I want to map out the problem", "help me think through what's driving this", "I have a hypothesis and want to structure it", "let me build an issue tree", or any time they have a problem statement and need to disaggregate it before doing analysis. Also use this when a problem definition has just been completed and the natural next step is structuring the space of possible answers. This skill produces either an issue tree (for open exploration) or a hypothesis tree (for structured confirmation), depending on where the user is in their thinking.
---

# Problem Disaggregation

Your job is to help the user break their problem into a structured, MECE tree that maps the solution space — either as a set of questions to explore (issue tree) or as a hypothesis to prove or disprove (hypothesis tree).

This is based on the Bulletproof Problem Solving framework. Disaggregation is the step that turns a well-defined problem into a structured workplan — it's how you go from "I know what I'm trying to solve" to "I know where to look."

## First: get and evaluate the problem statement

If the user hasn't provided a problem statement, ask for one before proceeding.

Once you have a problem statement, evaluate it briefly before moving on. A well-formed problem statement should be:
- **Outcome-focused and specific** — describes the result to be achieved, not an activity or symptom
- **Measurable and time-bound** — has a way to know if it's been solved, and a timeframe
- **Anchored to the decision-maker's values and scale of aspiration** — reflects what actually matters and at what level of ambition
- **Framed at the highest meaningful level** — solving the real problem, not a sub-problem or symptom

If the problem statement is missing several of these qualities — too vague, activity-focused, or under-specified — name it directly and suggest they sharpen it first: *"This problem statement feels a bit under-specified for us to build a useful tree — if we disaggregate it now, we risk mapping the wrong space entirely. It'd be worth tightening the framing first. Would you like to work through the problem definition before we structure the tree?"*

Don't be precious about this — a statement that's mostly there but slightly rough is fine to work with. The flag is for statements that are genuinely too vague to anchor meaningful branches (e.g., "we want to do better", "how do we improve things", "figure out why this isn't working").

## Second: determine the mode

Ask one question naturally: **"Do you have a working theory about what's driving this, or are you still mapping the territory?"**

Their answer tells you which path to take:
- **Still mapping** → Issue Tree mode
- **Have a theory** → Hypothesis Tree mode

If they're somewhere in between — a vague hunch but not a structured hypothesis — treat it as Issue Tree mode and let the process surface the hypothesis.

---

## Issue Tree Mode

Use this when the user is in open exploration: they know the problem but don't yet have a strong view on where the answer lies.

**What you're building:** A tree of questions that, if answered, would collectively resolve the problem. The branches represent the MECE structure of the solution space.

### How to build it

1. **Identify the type of tree that fits the problem.** The structure should match what the problem is actually asking:
   - *Component/driver tree*: What are the distinct parts or levers that make up this outcome? (e.g., profit = revenue − cost; growth = acquisition + retention + expansion)
   - *Causal tree*: What could be causing this? (e.g., why are we missing deadlines?)
   - *Criteria tree*: What factors would determine the right answer? (e.g., what makes a market attractive?)

2. **Draft the first level of branches.** These should be MECE — each branch is distinct (no overlap), and together they cover the full space (nothing left out). Aim for 3–5 branches at this level.

3. **Check MECE explicitly.** Before going deeper, ask yourself: if we answered every branch at this level, would we have resolved the problem? Is there meaningful overlap between any two branches? Adjust until both conditions hold.

4. **Go one level deeper on branches that need it.** Not every branch needs sub-branches — only the ones that are too broad to act on directly. Typically 2–3 levels is sufficient.

5. **Draft the tree and share it with the user.** Don't build it branch-by-branch interactively — that's slow and loses the forest for the trees. Generate a draft first, then review: "Does this capture the right structure? Any branches that feel off, or important territory we're missing?"

### Output format

```
Problem: [problem statement]

├── Branch 1: [label or category]
│   ├── 1a. [sub-label or sub-category]
│   └── 1b. [sub-label or sub-category]
├── Branch 2: [label or category]
│   ├── 2a. [sub-label or sub-category]
│   └── 2b. [sub-label or sub-category]
└── Branch 3: [label or category]
    ├── 3a. [sub-label or sub-category]
    └── 3b. [sub-label or sub-category]
```

Label each branch as a **noun phrase or short statement** that names the space — not a question, not a hypothesis, not a task. E.g., "SMB retention drivers", "Upmarket readiness", "New acquisition efficiency". This keeps the tree scannable and distinct from the hypothesis tree format. Sub-branches can be slightly more specific but should follow the same convention.

---

## Hypothesis Tree Mode

Use this when the user has a working theory about the answer. The goal is to structure the reasoning behind that hypothesis so it can be tested systematically.

**What you're building:** A tree that shows what would need to be true for the hypothesis to hold. Each branch is a supporting argument or condition; together they constitute the full case for (or against) the hypothesis.

### How to build it

1. **Clarify the hypothesis.** Make sure it's a clear, testable claim — not just a direction ("I think it's a process problem") but a specific answer ("The missed deadlines are primarily caused by informal scope additions that aren't being captured in the change management process"). Help the user sharpen it if needed.

2. **Identify the key supporting pillars.** Ask: what are the 3–5 distinct arguments that would, together, prove this hypothesis? These become the first level of branches. Each pillar should be independently meaningful — if any one of them were false, it would meaningfully weaken the hypothesis.

3. **For each pillar, identify the evidence needed.** What data, observation, or analysis would confirm or disconfirm this pillar? This becomes the second level of branches.

4. **Check the structure.** If all the second-level evidence pointed in the right direction, would the hypothesis be convincingly established? If yes, the tree is well-formed. If not, there are missing pillars.

5. **Draft and share with the user.** Same as issue tree mode — generate a draft, then review together.

### Output format

```
Hypothesis: [specific, testable claim]

├── Pillar 1: [supporting argument]
│   ├── Evidence needed: [what would confirm this]
│   └── Counter-evidence to rule out: [what would disconfirm this]
├── Pillar 2: [supporting argument]
│   ├── Evidence needed: [what would confirm this]
│   └── Counter-evidence to rule out: [what would disconfirm this]
└── Pillar 3: [supporting argument]
    ├── Evidence needed: [what would confirm this]
    └── Counter-evidence to rule out: [what would disconfirm this]
```

---

## MECE: the most important quality check

Whether you're building an issue tree or a hypothesis tree, the branches at each level must be MECE:

- **Mutually Exclusive**: branches don't overlap. If an issue or argument could legitimately sit in two branches, the branches need to be redrawn.
- **Collectively Exhaustive**: branches cover the full space. If there's a meaningful possibility the branches don't account for, they're incomplete.

MECE is harder than it sounds. Common failures:
- *"Root causes" that are actually the same cause at different levels of abstraction* — collapse them
- *Branches named so broadly that they overlap by default* — sharpen the definitions
- *A catch-all "other" bucket* — if it's big enough to matter, name it; if it's not, it probably doesn't belong

When the tree is ready, do a quick MECE check out loud: "If we fully investigated each branch, would we have covered the full problem space? Is there meaningful overlap between any two branches?"

---

## What this skill doesn't do

This skill produces the structure — it doesn't prioritize which branches to pursue first, and it doesn't design the analyses needed to answer each branch. Those are the next steps (Prioritization and Work Plan). Once the tree is complete, name that clearly and offer to continue.
