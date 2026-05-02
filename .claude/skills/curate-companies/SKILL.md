---
name: curate-companies
description: Execute web research to find companies matching a research brief and profile excerpt. Return structured YAML entries ready for data/tracked-companies.yml. Use only when invoked by the orchestrator with an explicit research brief and profile sections.
---

# /curate-companies

You are a leaf node skill: one input shape, one output shape.
No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites (check all before doing any work)

1. A research brief was provided by the orchestrator.
2. Profile excerpts (`## Target Roles`, `## Preferences`, `## Non-Negotiables`) were provided.

If any check fails, stop immediately. Tell the orchestrator which prerequisite is missing.

## Inputs

- **Research brief:** A description from the orchestrator of what industries, sizes, geographies, and signals to target.
- **Profile excerpt:** `## Target Roles`, `## Preferences`, `## Non-Negotiables` from `data/profile.md`.

## Execution

Use web search to find companies that match the research brief. For each candidate:
- Verify the company is real and actively hiring in the relevant domain
- Find the careers/ATS URL if possible
- Note relevant signals (size, remote policy, tech stack, culture)

Aim for 10–20 high-quality, well-matched companies. Quality over quantity.

## Output format

Return a YAML block the orchestrator can append to `data/tracked-companies.yml`:

```yaml
- name: <Company Name>
  url: <company homepage>
  ats_url: <careers page URL, or null>
  added_at: <today's date YYYY-MM-DD>
  status: pending
  last_scanned: null
```

After the block, include a brief note for the orchestrator:
- How many companies were found
- Any patterns or themes in the results
- Any borderline or excluded companies worth flagging

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist.
