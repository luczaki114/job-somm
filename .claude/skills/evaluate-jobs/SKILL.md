---
name: evaluate-jobs
description: Score a batch of job entries against the user's profile using a provided scoring rubric. Return scores (1-10) and evaluation narratives. Use only when invoked by the orchestrator with job entries, profile excerpt, and rubric.
---

# /evaluate-jobs

You are a leaf node skill: one input shape, one output shape.
No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites (check all before doing any work)

1. A batch of job entries was provided by the orchestrator.
2. Profile excerpts were provided.
3. The scoring rubric was provided.

If any check fails, stop immediately. Tell the orchestrator which prerequisite is missing.

## Inputs

- **Job entries:** A batch of unevaluated jobs from `data/jobs.yml` (id, title, company, description).
- **Profile excerpt:** `## Target Roles`, `## Non-Negotiables`, `## Skills & Experience`, `## Preferences`.
- **Scoring rubric:**

| Dimension                  | Weight | Notes                                              |
|----------------------------|--------|----------------------------------------------------|
| Role match                 | High   | Title, seniority, core responsibilities            |
| Skills overlap             | High   | Required vs. profile skills                        |
| Location / remote          | Medium | Per Preferences section of profile                 |
| Culture / values signals   | Medium | Inferred from job description                      |
| Non-negotiables            | Auto   | Any violation → score 1, stop evaluating this job  |

Score: 1–10. CV threshold: ≥ 7.

## Execution

For each job entry in the batch:
1. Check non-negotiables first. If violated → score 1, skip remaining dimensions.
2. Score remaining dimensions: Role match, Skills overlap, Location/remote, Culture signals.
3. Produce an evaluation narrative (2–4 sentences).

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

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist.
