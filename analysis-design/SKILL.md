---
name: analysis-design
description: >
  Design rigorous, right-sized analyses for each workstream in a problem-solving investigation.
  Use this skill whenever the user has a work plan and needs to design the specific methodology,
  data requirements, success criteria, and key assumptions for one or more analyses. Trigger when
  the user says things like "design the analysis", "how should I approach this analysis", "what
  does good look like for this workstream", or when they've just completed a Work Plan and are
  ready to execute. Also triggers as the natural downstream step from the Work Plan skill.
---

# Analysis Design

The work plan defines what to investigate. This skill designs how — methodology, data requirements, the "good enough" bar, and the key question: what result would change the answer? Getting this right upfront prevents two failure modes: gold-plating (over-investing in analysis that doesn't need it) and polishing the turd (investing rigorously in an analysis that shouldn't be done at all).

## Step 1: Scope the session

Ask the user which analyses they want to design. If they're coming from a Work Plan, the list is already defined.

Once you have the list, recommend a mode and explain the tradeoff:

**Sequential (one at a time):** Better when analyses are dependent on each other, when the user wants to stay closely in the loop on each design, or when there are 1–2 high-stakes analyses that warrant deep focus.

**Parallel (all at once):** Better when analyses are independent and the user wants to move fast. Requires more upfront context from the user, and produces all designs in one pass. More tokens, less back-and-forth.

Name the tradeoff directly — something like: "You have 3 analyses. Two are fully independent and one depends on the first. I'd suggest we design the foundational one first, then run the other two in parallel — but if you want to go faster, we can try all three at once. Your call." Let the user decide.

## Step 2: Worthiness check (before designing anything)

Before investing in methodology design, run a quick check on each analysis:

1. **Does it answer the branch question?** If the analysis would produce interesting data but not actually help resolve whether the branch hypothesis is true or false, say so. Don't design it — redesign it or flag it for removal.

2. **Is the level of rigor proportionate to the branch's importance?** If this is a quick check or a secondary branch, the analysis should be lightweight by design. If someone is proposing a 3-month study for a branch that was marked "quick check / opportunistic," name that tension and redirect.

3. **Is this the right moment?** Some analyses can only be done after other findings are in. If an analysis is designed to investigate a dependent question, flag it and suggest sequencing.

If an analysis fails the worthiness check, say so plainly. It's better to kill a bad analysis before designing it than to design it well and execute it anyway.

## Step 3: Design each analysis

For each analysis that passes the worthiness check, work through these dimensions:

### The precise question
Sharpen the question from the work plan into a single, answerable sentence. "Understand retention" is not a question. "Do SMBs who churn within 90 days share identifiable characteristics at signup that distinguish them from retained customers?" is. The question should be specific enough that you could imagine what a definitive answer would look like.

### Methodology
Choose the right approach and explain why it fits. Common types:
- **Cohort / quantitative analysis** — best when you have longitudinal data and want to identify patterns or causal signals
- **Structured interviews / qualitative** — best when you need to understand why, not just what, and when the answer isn't in the data
- **Desk research / benchmarking** — best for context and calibration, not for primary conclusions
- **Experiment / A/B test** — best when you need to prove causation and have the sample size and control to run it
- **Document / process audit** — best for understanding how something is supposed to work vs. how it actually works

Don't default to "interviews + data analysis" for everything. Pick the method that actually fits the question.

### Data requirements
List what you need to run the analysis. Flag any gaps — data that doesn't exist, requires new collection, or requires access you may not have. If a gap is significant, it may change the methodology or the timeline.

### The "good enough" bar
Define the minimum threshold for a conclusion before starting the analysis. This is the most important and most often skipped step. Ask: "What would you need to see to feel confident enough to act?"

Good enough is not the same as conclusive. For a quick check, it might be "three out of five interviewees mention the same thing." For a primary analysis, it might be "a statistically significant difference in churn rates between cohorts." The bar should match the stakes.

Explicitly set this before starting — not after the analysis is done. Post-hoc bars are almost always adjusted to match whatever you found.

### What would change the answer
Identify 1–2 results that would flip the conclusion. This disciplines the analysis: if you can't think of any result that would change your mind, you're not actually investigating — you're confirming. If there is a result that would flip things, make sure your analysis is designed to surface it.

This also serves as a natural stopping rule: once you have enough signal to determine which side of the flip you're on, you're done.

### Key assumptions
Name the 1–2 biggest assumptions the analysis rests on. If these turn out to be wrong, the analysis won't give you what you need. Naming them upfront lets you check them quickly before investing.

## Step 4: Produce the output

For each analysis, produce a concise design brief:

---
**Analysis: [Name]**
**Branch:** [Which branch this addresses]
**Priority:** [Primary / Secondary / Quick Check]

**Question:** [Single precise question]

**Methodology:** [Chosen approach + one-sentence rationale]

**Data required:** [What you need; flag any gaps]

**Good enough bar:** [Minimum threshold for a conclusion]

**What would change the answer:** [1–2 results that would flip the conclusion]

**Key assumptions:** [1–2 things that must be true for this to work]

**Estimated effort:** [Rough sense of time/resources]
---

For quick checks, this brief can be much shorter — two or three lines is fine if the analysis is genuinely simple.

## Step 5: Handoff

Close with: "Analysis designs are set. The next step is execution — running the analyses, collecting the data, and synthesizing findings. When you have results in hand, the Synthesis skill can help you pull the threads together into an answer to the original problem."

## Things to watch for

- **The turd-polishing trap:** If an analysis is destined for a branch that was deprioritized or marked opportunistic, don't let the user invest heavily in designing it. A light treatment is the right treatment — sometimes the right answer is "just check if X is above or below Y and move on."
- **The over-specified methodology:** There's a version of this skill that produces 3-page analysis plans nobody reads. Keep it tight. The brief exists to align before starting, not to document everything.
- **The unfalsifiable question:** If the question is framed so that almost any result would "confirm" the hypothesis, flag it. Good analysis design starts with a question that could be answered either way.
- **The missing stopping rule:** If the user doesn't have a "good enough" bar, they'll keep collecting data indefinitely. Make sure one exists before they start.
