---
name: generate-cv
description: Generate a tailored CV for a single high-scoring job. Use when the user asks to generate a CV, apply to a job, or write a resume for a specific role. Requires a job-id from data/jobs.json with score ≥ 7 and cv_generated: false. Also suggest it proactively when jobs.json has high-scoring entries with cv_generated: false and skipped: false.
---

# generate-cv

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites (check all before doing any work)

1. A `job-id` was provided as an argument.
2. `data/jobs.json` contains an entry with that exact id.
3. That entry has `score ≥ 7`.
4. `data/profile.md` exists with non-empty `## Work History` and `## Skills & Experience`.

If any check fails, stop immediately. Tell the orchestrator which prerequisite is missing and what's needed to fix it.

## Inputs

Read only these from `data/profile.md`:
- `## Work History`
- `## Skills & Experience`
- `## Target Roles`

Also read the full job entry from `data/jobs.json` (title, company, description, evaluation).

## Output

Generate a tailored CV as a Markdown document.

The CV should:
- Open with a short professional summary targeting this specific role
- Reorder and emphasize skills/experience that match the job's key requirements
- Use the job description's language where it fits naturally — not keyword-stuffed
- Include full work history from profile, framed toward this role
- Be honest — do not fabricate or exaggerate experience

Structure:
```
# [Full Name]
[Contact info — use what's in profile, or leave placeholder]

## Summary

## Skills

## Experience

## Education
```

Return the full CV content. The orchestrator will save it to `output/<job-id>.md` and set `cv_generated: true` and `cv_path: "output/<job-id>.md"` on the job entry in `data/jobs.json`.
