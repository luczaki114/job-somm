---
name: detect-ats
description: Fingerprint the ATS system for a batch of companies. Returns ats_type and ats_url for each entry. Use when tracked_companies.json contains entries with ats_type null. Does not write to data/ directly.
---

# detect-ats

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites

1. A batch of company entries was provided by the orchestrator (entries where `ats_type` is null).

If not provided, stop immediately.

## Inputs

- **Company entries:** Array of objects with `name`, `url`, `careers_url` fields.

## Execution

For each company, work through these steps in order and stop at the first match:

**Step 1 — Pattern-match the careers URL**

Check `careers_url` against known ATS URL patterns. API-accessible types have a usable `ats_url`; Playwright-only types are flagged for browser scraping.

| Pattern | ats_type | ats_url |
|---------|----------|---------|
| `boards.greenhouse.io/{slug}` | `greenhouse` | `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs` |
| `jobs.lever.co/{slug}` | `lever` | `https://api.lever.co/v0/postings/{slug}` |
| `jobs.ashbyhq.com/{slug}` | `ashby` | `https://api.ashbyhq.com/posting-api/job-board/{slug}/jobs` |
| `jobs.smartrecruiters.com/{slug}` | `smartrecruiters` | `https://api.smartrecruiters.com/v1/companies/{slug}/postings` |
| `{company}.recruitee.com` | `recruitee` | `https://{company}.recruitee.com/api/offers/` |
| `{company}.bamboohr.com/careers` | `bamboohr` | `https://{company}.bamboohr.com/careers/list` |
| `{company}.wd*.myworkdayjobs.com` | `workday` | `null` |
| `{company}.icims.com/jobs` | `icims` | `null` |
| `{company}.taleo.net/careersection` | `taleo` | `null` |
| `{company}.successfactors.com` | `successfactors` | `null` |
| `{company}.teamtailor.com` | `teamtailor` | `null` |
| `ats.rippling.com/{slug}` | `rippling` | `null` |
| `jobs.jobvite.com/{slug}` | `jobvite` | `null` |

If matched, record result and move to next company.

**Step 2 — Fetch and fingerprint the careers page**

If Step 1 found no match, fetch `careers_url` (WebFetch) and scan the response for ATS fingerprints:
- Script `src` or iframe `src` pointing to a known ATS domain
- Link or form `action` URLs containing any of: `greenhouse.io`, `lever.co`, `ashbyhq.com`, `smartrecruiters.com`, `recruitee.com`, `bamboohr.com`, `myworkdayjobs.com`, `icims.com`, `taleo.net`, `successfactors.com`, `teamtailor.com`, `rippling.com`, `jobvite.com`
- Meta tags or `data-` attributes referencing ATS platforms

Extract the company slug from any matched URL to construct `ats_url`.

**Step 3 — Web search fallback**

If Step 2 found no match, search: `"{company name}" jobs site:boards.greenhouse.io OR site:jobs.lever.co OR site:jobs.ashbyhq.com OR site:jobs.smartrecruiters.com OR site:recruitee.com`

If a match is found, extract the slug and construct `ats_url` as above.

**Step 4 — No ATS found**

If all steps fail: `ats_type: "playwright-only"`, `ats_url: null`.

## Parent / shared board detection

When a match is found via Step 2 or Step 3, compare the detected ATS slug against the company name being searched. If the slug belongs to a different company (e.g., searching "Tock", finding slug `squarespace`), the board is a parent or shared board. In this case, set `scan_filter` to the searched company name in lowercase. This instructs `company-scan` to filter results to only listings that mention the company name.

If the slug matches the company name (or a close variant), set `scan_filter: null`.

## Output format

Return a JSON array — one entry per company processed:

```json
[
  {
    "name": "Company Name",
    "ats_type": "greenhouse",
    "ats_url": "https://boards-api.greenhouse.io/v1/boards/{slug}/jobs",
    "scan_filter": null
  }
]
```

Set `scan_filter` to a lowercase keyword string when a parent/shared board is detected, otherwise `null`.

After the block, include a one-line summary: how many were API-detected vs. flagged as `playwright-only`.

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator persist to `tracked_companies.json`.
