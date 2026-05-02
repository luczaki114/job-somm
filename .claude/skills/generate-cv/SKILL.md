---
name: generate-cv
description: Generate a tailored CV for a single high-scoring job. Use this skill when the user asks to generate a CV, apply to a job, or write a resume for a specific role. Requires a job-id from data/jobs.yml with score ≥ 7. Also suggest it proactively when jobs.yml has high-scoring entries with no file in applications/.
---

# /generate-cv

You are a leaf node skill: one input shape, one output shape.
No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites (check all before doing any work)

1. A `job-id` was provided as an argument.
2. `data/jobs.yml` contains an entry with that exact id.
3. That entry has `score ≥ 7`.
4. `data/profile.md` exists with non-empty `## Work History` and `## Skills & Experience`.

If any check fails, stop immediately. Tell the planner which prerequisite is missing and what's needed to fix it.

## Context package

Read only these from `data/profile.md`:
- `## Work History`
- `## Skills & Experience`
- `## Target Roles`

Also read the full job entry from `data/jobs.yml` (title, company, description, evaluation).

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

Return the full CV content. The planner will save it to `applications/<job-id>.md` and
update the `cv_path` field in `data/jobs.yml`.
