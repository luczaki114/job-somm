---
name: company-scan
description: Fetch open job listings for a single tracked company. Uses the ATS API if available, falls back to Playwright. Returns structured job entries for jobs.json. Use only when invoked by the orchestrator with a company entry from tracked_companies.json.
---

# company-scan

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites

1. A single company entry was provided by the orchestrator.
2. The entry has `ats_type` set (not null).
3. The entry has `careers_url` set.

If any check fails, stop immediately. Tell the orchestrator which prerequisite is missing.

## Inputs

- **Company entry:** Single object from `tracked_companies.json` with fields: `name`, `url`, `careers_url`, `ats_type`, `ats_url`, `scan_filter`.

## Execution

### Path A — ATS API (preferred)

If `ats_type` is `greenhouse`, `lever`, `ashby`, `smartrecruiters`, `recruitee`, or `bamboohr` and `ats_url` is set:

1. Fetch `ats_url` using WebFetch.
2. Parse response into job entries using the known shape for that provider.
3. If the API call fails or returns no jobs → fall through to Path B.

**Known response shapes:**

- **Greenhouse:** `{ jobs: [{ id, title, location: { name }, absolute_url, content, updated_at }] }`
- **Lever:** `[{ id, text, hostedUrl, description, createdAt, categories: { location } }]`
- **Ashby:** `{ results: [{ id, title, location, jobUrl, descriptionHtml, publishedAt }] }`
- **SmartRecruiters:** `{ content: [{ id, name, location: { city, country }, ref, releasedDate }] }`
- **Recruitee:** `{ offers: [{ id, title, city, country, url, created_at }] }`
- **BambooHR:** `[{ id, title, location, department, url }]`

### Path B — Playwright (fallback)

If `ats_type` is `workday`, `icims`, `taleo`, `successfactors`, `teamtailor`, `rippling`, `jobvite`, `playwright-only`, or if Path A failed:

1. Navigate to `careers_url` using Playwright.
2. Locate job listing elements — look for repeated link patterns containing role titles, department, and location.
3. Extract: title, url, location, department if available.
4. Do not scrape full job descriptions in this pass — the listing URL is sufficient for downstream evaluation.

## Output format

Return a JSON array — one entry per open listing found:

```json
[
  {
    "id": "{company-slug}-{role-slug}",
    "title": "Senior Frontend Engineer",
    "company": "Company Name",
    "company_slug": "company-name",
    "url": "https://...",
    "description": "...",
    "posted_at": "2026-05-01",
    "score": null,
    "evaluation": null,
    "company_fit": null,
    "skipped": false,
    "cv_generated": false,
    "cv_path": null,
    "cover_letter_generated": false,
    "cover_letter_path": null
  }
]
```

- Generate `id` as `{company-slug}-{role-slug}`: both lowercase, hyphenated, no special characters.
- `description` may be empty string if Path B was used — that is acceptable.
- `posted_at` may be null if not available from the source.
- Deduplicate: omit any listing with the same title + company as another entry.
- **scan_filter:** If the company entry has a non-null `scan_filter`, drop any listing whose title and description do not contain the filter string (case-insensitive). This handles parent/shared boards where the ATS slug belongs to a different company.

Return an empty array `[]` if no listings are found — do not error.

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator append entries to `jobs.json`.
