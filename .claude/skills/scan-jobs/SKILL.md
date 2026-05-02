---
name: scan-jobs
description: STUB — NOT IMPLEMENTED. Intended to fetch job listings for a tracked company and return structured job entries for data/jobs.yml. Do not invoke; this is a placeholder only. If the user asks about job scanning or /scan-jobs, explain it is deferred and describe what's needed to build it.
---

# /scan-jobs — STUB

**This skill is not implemented.**

If invoked, stop immediately and tell the user:

> `/scan-jobs` is not yet built. It's deliberately deferred — see `PLAN.md` section 11 for
> the design questions that need to be resolved before it can be scoped and implemented.

## Why it's deferred

This skill is the crux of the business logic. Key decisions are not yet made:

- Max jobs per company (avoid unbounded scraping)
- Keyword pre-filtering strategy (reduce web calls)
- Whether the skill processes one company or loops over the full list
- Resolution of OQ-1: bulk data write strategy (see CLAUDE.md)
- Resolution of OQ-2: jobs file format (see CLAUDE.md)
- Exact output contract the orchestrator expects back

## When to build it

Revisit when:
1. OQ-1 and OQ-2 are resolved (see CLAUDE.md OQ board)
2. The user has a concrete jobs data volume estimate
3. The exact output contract is agreed upon

## Intended future behavior (design notes only, not implemented)

When implemented, this must remain a **pure executor (leaf)**:
- The orchestrator decides which companies to scan and when.
- This skill receives a single company entry from `tracked-companies.yml`.
- It fetches job listings from the company's ATS URL.
- It returns structured job entries in the `data/jobs.yml` shape.
- The orchestrator persists results to `data/jobs.yml`.
