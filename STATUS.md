# Bulletproof Problem Solving — Skill Suite Status
**Last updated:** 2026-03-30

## What we're building

A suite of Claude skills based on the Bulletproof Problem Solving (BPPS) framework (Conn & McLean / McKinsey). Each skill maps to one step in the 7-step BPPS process and is designed to work as a standalone tool and as a chain.

---

## Completed skills

### Skill 1: Problem Definition
**Path:** `problem-definition/SKILL.md`
**What it does:** Guides the user through defining a crisp problem statement. Conversational approach — asks questions to surface key dimensions, then proposes a tight statement for validation.
**Key design choices:**
- Three named qualities: outcome-focused/SMART-plus, solution-space-preserving, highest-level framing
- "Scale of aspiration" explicitly surfaced (e.g., Series A narrative = size of win matters)
- Flags if user is undershooting their actual aspiration
**Eval status:** Ran iteration 1 evals. Results were good. Moved on.

---

### Skill 2: Problem Disaggregation
**Path:** `problem-disaggregation/SKILL.md`
**What it does:** Builds either an issue tree or hypothesis tree from a problem statement. Single skill, two modes — determined by one natural question.
**Key design choices:**
- Issue tree branches = noun phrases/labels (not questions)
- Hypothesis tree uses claim → pillars → evidence needed + counter-evidence structure
- If problem statement is too vague, redirects to Skill 1 rather than proceeding
**Eval status:** Ran iteration 1 evals. User feedback: issue tree branch framing (noun phrases vs questions) validated. Hypothesis tree structure with evidence/counter-evidence landed very well. Moved on without a second iteration.

---

### Skill 3: Prioritization
**Path:** `prioritization/SKILL.md`
**What it does:** Prioritizes issue tree or hypothesis tree branches using a 2×2 Impact × Feasibility matrix, with optional prior probability as a third dimension.
**Key design choices:**
- Accepts either a formal tree or a loose verbal description of branches
- Explicitly elicits user's prior before scoring
- If prior conflicts with feasibility, names the tension explicitly rather than validating the prior
- Output: 2×2 matrix + ranked list with reasoning + MECE check + handoff to Work Plan
**Eval status:** Ran iteration 1 evals. 100% pass rate with skill vs 27% without. User feedback: "great" on eval 0, "really strong" on eval 2. Minor note on eval 1 transcript formatting (low priority). Skill is done — no second iteration needed.

---

## All 7 skills complete

### Skill 4: Work Plan Design
**Path:** `work-plan/SKILL.md`
**What it does:** Given a prioritized branch list, designs the workplan: what analyses to run, data sources, ownership, and sequencing within a time constraint.
**Eval status:** Completed iteration 1. Skill done.

---

### Skill 5: Analysis Design
**Path:** `analysis-design/SKILL.md`
**What it does:** For each analysis in the work plan, designs the specific methodology: framing the question, choosing the analytical approach, identifying data needed, defining "good enough."
**Eval status:** Completed iteration 1. Skill done.

---

### Skill 6: Synthesis
**Path:** `synthesis/SKILL.md`
**What it does:** Takes completed analyses and synthesizes across branches. Forces a conclusion (with what supports AND challenges it), applies pyramid structure, flags residual uncertainty, hands off to Communication.
**Key design choices:**
- Explicit "what challenges the conclusion" section — baseline Claude omits this
- Residual uncertainty framed with materiality (would this change the recommendation?)
- Step 7 handoff: structured pass to Communication skill
**Eval status:** 100% with skill vs 47% without. Delta +0.53.

---

### Skill 7: Communication
**Path:** `communication/SKILL.md`
**What it does:** Structures findings for communication to a specific audience. Covers logical argument structure only (not formatting). Asks audience questions first to determine lead-with-conclusion vs. build-to-conclusion approach.
**Key design choices:**
- Three failure modes: bottom-up storytelling, data dumping, wrong opening for audience
- Asks 3 audience questions before prescribing any structure
- Lead vs. build decision made explicit with reasoning
- Anticipated pushback: name it yourself before the audience raises it
- Handoff to formatting skill
**Eval status:** 100% with skill vs 53% without. Delta +0.47.

---

### Optional meta-skills (discussed but not committed)
- Problem framing check (is this the right problem?)
- Issue tree quality review (is this tree MECE?)
- Hypothesis validation (is this testable?)

---

## Suite complete

All 7 BPPS skills are built and evaluated. The chain runs:
Problem Definition → Disaggregation → Prioritization → Work Plan → Analysis Design → Synthesis → Communication

Python for eval viewer: `/opt/homebrew/bin/python3.13`
grading.json goes in `run-1/` subdirectory within each config folder.
