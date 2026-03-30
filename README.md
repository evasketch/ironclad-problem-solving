# Ironclad Problem Solving

A suite of 7 Claude Code skills for structured problem solving, based on the McKinsey / Conn & McLean framework. Each skill handles one step in the process and is designed to work standalone or as a chain.

## The Skills

| # | Skill | What it does |
|---|-------|-------------|
| 1 | `problem-definition` | Defines a crisp, outcome-focused problem statement |
| 2 | `problem-disaggregation` | Builds an issue tree or hypothesis tree |
| 3 | `prioritization` | Scores branches by impact × feasibility, surfaces tensions |
| 4 | `work-plan` | Designs analyses, assigns ownership, sequences work |
| 5 | `analysis-design` | Designs methodology for each analysis |
| 6 | `synthesis` | Forces a conclusion, applies pyramid structure, names residual uncertainty |
| 7 | `communication` | Structures findings for a specific audience (logical argument only — not formatting) |

## How to use

These are [Claude Code](https://claude.ai/code) skills. To install:

1. Copy the skill directories into your `~/.claude/skills/` directory
2. Claude will automatically pick them up in your next session

Each skill triggers when relevant (e.g., "help me define this problem", "build me an issue tree", "how do I communicate this to the board"). You can also chain them explicitly by asking Claude to move to the next step after completing one.

## The chain

```
Problem Definition
      ↓
Problem Disaggregation (issue tree or hypothesis tree)
      ↓
Prioritization (impact × feasibility matrix)
      ↓
Work Plan (analyses, owners, sequencing)
      ↓
Analysis Design (methodology per analysis)
      ↓
Synthesis (conclusion + pyramid structure)
      ↓
Communication (audience-tailored argument structure)
```

## Design principles

- **Ask before prescribing.** Each skill surfaces the key decision (e.g., issue tree vs. hypothesis tree, lead vs. build to conclusion) rather than assuming.
- **Logical structure, not formatting.** The communication skill handles argument sequencing. Formatting (slides, memos, docs) is a separate concern.
- **Pyramid principle throughout.** Answer first, evidence second — from synthesis onward.
- **Name the tension.** Skills are designed to surface the uncomfortable thing (the challenging evidence, the anticipated pushback, the estimate that didn't hold) rather than smooth over it.
