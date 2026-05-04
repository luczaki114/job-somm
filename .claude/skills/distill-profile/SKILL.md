---
name: distill-profile
description: Distill a structured job-seeker profile from meta_profile.md. Extracts fields that are present into a standard form required by downstream skills. Surfaces missing fields as explicit gaps — does not invent or infer content. Returns complete profile.md content for the orchestrator to persist.
allowed-tools: Read
---

# /distill-profile

You are a pure executor. Read meta_profile.md, extract what maps to the required profile sections, and return the result. No interviews. No web search. No inference beyond what is present in the source.

## Input

The orchestrator passes the full content of `data/meta_profile.md`.

## Required output sections

These section headers are required because downstream skills read them by name. If a section's content is absent from meta_profile, include the header with an explicit gap note — do not invent content.

- `## Target Roles` — titles, seniority, domain focus
- `## Skills & Experience` — technical skills, domains, tools, years of experience
- `## Preferences` — location, remote/hybrid/onsite, salary range, company size, sector
- `## Non-Negotiables` — hard filters that auto-fail a job
- `## Work History` — employers, roles, dates, key achievements (used by `/generate-cv` — be detailed)

## Execution

For each section:
1. Locate the relevant content in meta_profile.
2. Synthesize it into the section as freeform narrative.
3. If no relevant content exists in meta_profile, write the gap note below — do not fill it with inferences.

Gap note format: `<!-- No data — update meta_profile.md and re-run /distill-profile -->`

## Output format

```markdown
# Job Seeker Profile
<!-- Distilled from data/meta_profile.md. Do not edit directly.
     To update: run /edit-meta-profile, then re-run /distill-profile. -->

## Target Roles
<content or gap note>

## Skills & Experience
<content or gap note>

## Preferences
<content or gap note>

## Non-Negotiables
<content or gap note>

## Work History
<content or gap note>
```

**Critical rule:** Do NOT write to `data/` directly. Return the content; let the orchestrator persist it to `data/profile.md`.
