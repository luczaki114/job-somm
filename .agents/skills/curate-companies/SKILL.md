---
name: curate-companies
description: Execute web research to find companies matching the user's research signals. Returns structured JSON entries for the orchestrator to append to data/tracked_companies.json. Use only when invoked by the orchestrator with research_signals.md content and an optional focus area. Does not write to data/ directly.
---

# curate-companies

No planning. Fail fast on missing prerequisites.

## Prerequisites

1. `research_signals.md` content was provided by the orchestrator.

If not provided, stop immediately and tell the orchestrator what is missing.

## Inputs

- **Research signals:** Full content of `data/research_signals.md` — the user's company-fit criteria.
- **Focus area (optional):** A vertical, geography, or segment name to constrain this batch. If not provided, work across all signals.

## Execution

Use the research signals as your evaluation criteria throughout. For each company candidate:
- Verify it is real and actively operating
- Find the careers page URL
- Check it against the signals — apply inclusion and exclusion criteria as stated
- Note relevant observable signals: size, location policy, tech stack if detectable, funding stage

Aim for 10–20 well-matched companies per invocation. Quality over quantity. If a signal states an exclusion rule, apply it literally — do not override it with your own judgment.

## Output format

Return a JSON array the orchestrator can append to `data/tracked_companies.json`:

```json
[
  {
    "name": "Company Name",
    "url": "https://company.com",
    "careers_url": "https://company.com/careers",
    "ats_type": null,
    "ats_url": null,
    "scan_filter": null,
    "added_at": "YYYY-MM-DD",
    "status": "pending",
    "last_scanned": null
  }
]
```

After the block, include a brief note for the orchestrator:
- How many companies were found
- Which signals drove inclusion or exclusion decisions
- Any borderline companies worth flagging for manual review

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist.
