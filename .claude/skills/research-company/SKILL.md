---
name: research-company
description: Generate a company fit brief using web search. Assesses the company against the user's research signals. Returns markdown content for data/company_fit/{slug}.md. Use only when invoked by the orchestrator with a company name and research_signals.md content.
---

# /research-company

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites

1. A company name was provided by the orchestrator.
2. Full content of `data/research_signals.md` was provided.

If either is missing, stop immediately.

## Inputs

- **Company name:** String — the company to research.
- **Research signals:** Full content of `data/research_signals.md` — the user's company-fit criteria.

## Execution

Search for the company across the following dimensions:

- Engineering culture: blog posts, tech talks, open source activity, stack signals
- Team structure and size
- Growth trajectory: recent funding, headcount changes, press coverage
- Culture and values: Glassdoor, LinkedIn, founder/leadership profiles
- Product focus and customer base
- Location and remote/hybrid policy

For each research signal provided, assess whether the company is a **strong fit**, **weak fit**, or **unknown** based on what you find.

## Output format

Return markdown structured as follows:

```markdown
# {Company Name} — Company Fit Brief
_Researched: {today's date}_

## Summary
One paragraph: who they are, what they build, and why they're relevant to this job search.

## Fit Assessment
| Signal | Finding | Verdict |
|--------|---------|---------|
| {signal from research_signals} | {what was found} | Strong / Weak / Unknown |

## Notable Signals
Key positives and negatives relative to the user's criteria — 3–6 bullet points.

## Open Questions
Anything worth investigating further before applying — 1–3 items. Omit section if none.

---
**Fit: Strong** | **Fit: Acceptable** | **Fit: Weak**
```

End the document with exactly one of the three fit verdicts in bold. This verdict is read by the orchestrator to gate job evaluation.

**Fit definitions:**
- `Strong` — meets most signals, no hard negatives
- `Acceptable` — meets some signals, minor concerns
- `Weak` — fails key signals or has a hard negative from the research signals

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist to `data/company_fit/{slug}.md`.
