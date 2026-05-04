---
name: evaluate-job
description: Score a batch of job entries against the user's profile using a provided scoring rubric. Return scores (1-10) and evaluation narratives. Use only when invoked by the orchestrator with job entries, profile excerpt, company briefs, and rubric.
---

# /evaluate-job

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites (check all before doing any work)

1. A batch of job entries was provided by the orchestrator.
2. Profile excerpts were provided.
3. The scoring rubric was provided.
4. Company briefs were provided for all companies in the batch.

If any check fails, stop immediately. Tell the orchestrator which prerequisite is missing.

## Inputs

- **Job entries:** A batch of unevaluated jobs from `data/jobs.json` (id, title, company, description).
- **Profile excerpt:** `## Target Roles`, `## Non-Negotiables`, `## Skills & Experience`, `## Preferences`.
- **Company briefs:** One `data/company_fit/{slug}.md` brief per company represented in the batch.
- **Scoring rubric:**

| Dimension                  | Weight | Notes                                              |
|----------------------------|--------|----------------------------------------------------|
| Company fit                | Auto   | Brief verdict `Weak` → score 1, stop evaluating   |
| Non-negotiables            | Auto   | Any violation → score 1, stop evaluating           |
| Role match                 | High   | Title, seniority, core responsibilities            |
| Skills overlap             | High   | Required vs. profile skills                        |
| Location / remote          | Medium | Per Preferences section of profile                 |
| Culture / values signals   | Medium | Inferred from job description and company brief    |

Score: 1–10. CV threshold: ≥ 7.

## Execution

For each job entry in the batch:

1. **Company fit gate.** Read the company brief. If the final verdict is `Weak` → score 1, set `company_fit: "weak"`, skip remaining dimensions.
2. **Non-negotiables check.** If any non-negotiable is violated → score 1, skip remaining dimensions.
3. **Score remaining dimensions:** Role match, Skills overlap, Location/remote, Culture signals.
4. **Produce an evaluation narrative** (2–4 sentences): what matched, what didn't, any red flags.
5. Set `company_fit` to the verdict from the brief (`"strong"`, `"acceptable"`, or `"weak"`).

## Output format

Return a JSON array with updated fields for each evaluated job:

```json
[
  {
    "id": "<job-id>",
    "score": 8,
    "company_fit": "strong",
    "evaluation": "Strong match on role and stack — React/TS at a Series B hospitality SaaS. Location is remote-friendly per preferences. Culture signals from brief align well. Minor concern: seniority level may trend IC4 rather than IC5."
  }
]
```

After the block, include a summary:
- How many scored ≥ 7 (CV-ready)
- How many are borderline (5–6)
- How many are clear misses (≤ 4)
- How many were gated out by weak company fit

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist.
