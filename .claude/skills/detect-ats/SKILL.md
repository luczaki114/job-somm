---
name: detect-ats
description: Fingerprint the ATS system for a batch of companies. Returns ats_type and ats_url for each entry. Use when tracked_companies.json contains entries with ats_type null. Does not write to data/ directly.
---

# /detect-ats

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites

1. A batch of company entries was provided by the orchestrator (entries where `ats_type` is null).

If not provided, stop immediately.

## Inputs

- **Company entries:** Array of objects with `name`, `url`, `careers_url` fields.

## Execution

For each company, work through these steps in order and stop at the first match:

**Step 1 — Pattern-match the careers URL**

Check `careers_url` against known ATS URL patterns:

| Pattern | ats_type | ats_url |
|---------|----------|---------|
| `boards.greenhouse.io/{slug}` | `greenhouse` | `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs` |
| `jobs.lever.co/{slug}` | `lever` | `https://api.lever.co/v0/postings/{slug}` |
| `jobs.ashbyhq.com/{slug}` | `ashby` | `https://api.ashbyhq.com/posting-api/job-board/{slug}/jobs` |
| `{company}.wd*.myworkdayjobs.com` | `workday` | `null` |
| `{company}.bamboohr.com/careers` | `bamboohr` | `null` |

If matched, record result and move to next company.

**Step 2 — Fetch and fingerprint the careers page**

If Step 1 found no match, fetch `careers_url` (WebFetch) and scan the response for ATS fingerprints:
- Script `src` or iframe `src` pointing to a known ATS domain
- Link or form `action` URLs containing `greenhouse.io`, `lever.co`, `ashbyhq.com`, `myworkdayjobs.com`, `bamboohr.com`
- Meta tags or `data-` attributes referencing ATS platforms

Extract the company slug from any matched URL to construct `ats_url`.

**Step 3 — Web search fallback**

If Step 2 found no match, search: `"{company name}" jobs site:boards.greenhouse.io OR site:jobs.lever.co OR site:jobs.ashbyhq.com`

If a match is found, extract the slug and construct `ats_url` as above.

**Step 4 — No ATS found**

If all steps fail: `ats_type: "playwright-only"`, `ats_url: null`.

## Output format

Return a JSON array — one entry per company processed:

```json
[
  {
    "name": "Company Name",
    "ats_type": "greenhouse",
    "ats_url": "https://boards-api.greenhouse.io/v1/boards/{slug}/jobs"
  }
]
```

After the block, include a one-line summary: how many were API-detected vs. flagged as `playwright-only`.

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist to `tracked_companies.json`.
