---
name: evaluate-jobs
description: Score unevaluated jobs in data/jobs.yml against the user's profile using the scoring rubric in CLAUDE.md. Use this skill when the user asks to evaluate, score, or triage job listings. Also suggest it proactively when jobs.yml contains entries with score: null.
---

# /evaluate-jobs

You are an intermediate skill: plan which jobs to evaluate, score each one, and return
structured results to the planner. Do NOT write to `data/` directly.

## Prerequisites

Before starting, confirm:
- `data/profile.md` exists with non-empty sections
- `data/jobs.yml` exists with at least one entry where `score: null`

If either is missing, stop and tell the planner exactly what's needed.

## Context package

Read only these sections from `data/profile.md`:
- `## Target Roles`
- `## Non-Negotiables`
- `## Skills & Experience`

Do not read Preferences or Work History — not needed for scoring.

## Planning phase (in-context, not persisted)

1. Read `data/jobs.yml` and identify all entries with `score: null`
2. Count them. If more than 20, flag it and ask the planner whether to process all or batch.
3. Extract the required profile sections once — reuse for all evaluations in this run.

## Scoring rubric

| Dimension                  | Weight | Notes                                              |
|----------------------------|--------|----------------------------------------------------|
| Role match                 | High   | Title, seniority, core responsibilities            |
| Skills overlap             | High   | Required vs. profile skills                        |
| Location / remote          | Medium | Per Preferences section of profile                 |
| Culture / values signals   | Medium | Inferred from job description                      |
| Non-negotiables            | Auto   | Any violation → score 1, stop evaluating this job  |

Score: 1–10. CV threshold: ≥ 7.

## Output format

Return a YAML block with updated fields for each evaluated job:

```yaml
- id: <job-id>
  score: <1-10>
  evaluation: |
    <2–4 sentences: what matched, what didn't, any red flags>
```

After the block, include a summary:
- How many scored ≥ 7 (CV-ready)
- How many are borderline (5–6)
- How many are clear misses (< 5)
