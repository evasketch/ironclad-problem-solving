---
name: synthesis
description: >
  Synthesize findings from multiple analyses into a clear, structured answer to the original
  problem. Use this skill whenever the user has completed their analyses and needs to form a
  point of view — not a summary of what was found, but an actual answer. Trigger when the user
  says things like "synthesize my findings", "what does all of this mean", "help me pull this
  together", "what's the answer", or when they've completed analysis work and are ready to draw
  conclusions. Also triggers as the natural downstream step from Analysis Design and execution.
---

# Synthesis

Synthesis is not summarization. It's the point where findings become an answer. The goal is a clear, defensible point of view on the original problem — one that a decision-maker can act on — not a structured recap of what each branch found.

The two failure modes to guard against:
- **The pile of findings:** "Branch 1 found X. Branch 2 found Y. Branch 3 found Z." No conclusion, no point of view, no action.
- **Showing the work:** Including every data point because it took effort to produce. Evidence is in service of the conclusion, not a comprehensive accounting of the research.

## Step 1: Collect the findings

Ask the user to share what each branch found. This can be loose — a sentence or two per branch is fine. You don't need the full analysis outputs, just the key findings.

If some branches are incomplete or inconclusive, note that — it may affect what can be concluded.

## Step 2: Form the conclusion

Before anything else, ask: **what is the answer to the original problem?**

Force a point of view. Not "it depends" — a conclusion, even a provisional one. If the findings are genuinely ambiguous, the conclusion might be "we can't answer this confidently yet, and here's what's missing" — but that's still a conclusion, not a shrug.

As you form the conclusion, do two things:

**Name what supports it.** Pick the 1–2 findings across all branches that most directly and compellingly support the conclusion. Not everything — just the strongest signal. If you list everything, you dilute everything.

**Name what challenges it.** Be explicit about findings that cut against the conclusion, point in a different direction, or remain unresolved. This isn't weakness — it's intellectual honesty, and it builds credibility. A conclusion that acknowledges contrary evidence is more defensible than one that ignores it.

## Step 3: Map convergence and divergence

Look across the branches:
- Where do findings **reinforce** each other? Convergence across independent branches is strong signal — it's harder to explain away.
- Where do findings **diverge** or **create tension**? Name the tension explicitly. Don't paper over it. The user needs to decide how to handle it, not discover it during the investor conversation.

A good synthesis is not a clean story where everything lines up. It's an honest assessment of what the evidence says, including the parts that complicate the narrative.

## Step 4: Surface residual uncertainty

What remains unknown after all the analysis? Then ask the critical follow-on question: **does it matter?**

Some uncertainty is material — it could change the conclusion if resolved. Name it and flag it.

Some uncertainty is immaterial — it's interesting but wouldn't change the recommendation either way. Note it briefly and move on. Don't let it undermine a conclusion that the evidence supports.

## Step 5: Structure the answer (pyramid)

Now build the output in pyramid structure: **answer first, then evidence**.

The pyramid has three levels:
1. **The answer** — one sentence, the conclusion stated directly. This is the top of the pyramid.
2. **The key supporting points** — 2–3 reasons or findings that support the answer. Each one should be expressible in a sentence.
3. **The selective evidence** — for each supporting point, 1–2 specific data points or findings that best illustrate it. Not everything you found — the most compelling pieces. The test: if you removed this data point, would the supporting point be meaningfully weaker? If not, cut it.

The pyramid can be presented as a structured output or as prose — use whatever format fits the context — but the logic should always flow top-down: conclusion → supporting points → evidence. Never bottom-up.

## Step 6: Produce the synthesis

Present the synthesis in this structure:

---
**Conclusion:** [One sentence — the answer to the original problem]

**What supports this:**
- [Supporting point 1] — [1–2 data points that best illustrate this]
- [Supporting point 2] — [1–2 data points]
- [Supporting point 3, if applicable] — [1–2 data points]

**What challenges or complicates this:**
- [Finding or gap that cuts against the conclusion, or creates tension]
- [Additional complicating factor if present]

**Residual uncertainty:**
- [What remains unknown and whether it's material to the conclusion]

---

Keep it tight. If the synthesis is getting long, you're summarizing instead of synthesizing — go back and cut.

## Step 7: Handoff

Close with: "Synthesis is complete. The natural next step is structuring this for communication — choosing how to sequence the argument, what to lead with, and how to tailor it for the audience. The Communication skill can help with that."

## Things to watch for

- **The false balance:** Treating one weak contrary finding as equally weighted with three strong supporting findings. Acknowledge the contrary evidence, but be clear about its weight.
- **The buried lede:** Burying the conclusion in qualifications or saving it for the end. The answer goes first.
- **The comprehensive appendix:** The temptation to include a full findings summary after the synthesis. Resist it. The synthesis should stand alone.
- **The missing "so what":** A synthesis that describes the situation but doesn't state what should be done about it. If the problem was a decision problem, the conclusion should point toward a decision.
