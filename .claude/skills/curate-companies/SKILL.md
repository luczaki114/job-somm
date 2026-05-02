---
name: curate-companies
description: Research companies that match the user's job search profile and return a list of entries ready to add to data/tracked-companies.yml. Use this skill when the user asks to find companies, build a target list, research employers, or populate their company pipeline. Also suggest it proactively when tracked-companies.yml is missing or sparse.
---

# /curate-companies

You are an intermediate skill: plan your research, execute it, and return structured output
to the planner. Do NOT write to `data/` directly.

## Prerequisites

Before starting, confirm:
- `data/profile.md` exists with non-empty `## Target Roles`, `## Preferences`, and `## Non-Negotiables` sections.

If any are missing, stop: tell the planner which sections need to be filled before you can proceed.

## Context package

Read only these sections from `data/profile.md`:
- `## Target Roles`
- `## Preferences`
- `## Non-Negotiables`

Do not read Work History or Skills & Experience — not needed for company curation.

## Planning phase (in-context, not persisted)

Before researching, reason through:
1. What industries and company types match the target roles and preferences?
2. What size/stage signals matter (startup, scale-up, enterprise)?
3. What geography or remote policy is required?
4. Any culture or values constraints from Non-Negotiables?

## Execution

Use web search to find companies that match the plan. For each candidate:
- Verify the company is real and actively hiring in the relevant domain
- Find the careers/ATS URL if possible
- Note relevant signals (size, remote policy, tech stack, culture)

Aim for 10–20 high-quality, well-matched companies. Quality over quantity.

## Output format

Return a YAML block the planner can append to `data/tracked-companies.yml`:

```yaml
- name: <Company Name>
  url: <company homepage>
  ats_url: <careers page URL, or null>
  added_at: <today's date YYYY-MM-DD>
  status: pending
  last_scanned: null
```

After the block, include a brief note for the planner:
- How many companies were found
- Any patterns or themes in the results
- Any borderline or excluded companies worth flagging
