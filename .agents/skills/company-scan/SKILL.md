---
name: company-scan
description: Fetch open job listings for a single tracked company. Uses the ATS API if available, falls back to Playwright. Returns structured job entries for jobs.json. Use only when invoked by the orchestrator with a company entry from tracked_companies.json.
---

# company-scan

No planning. No inference about missing data. Fail fast on missing prerequisites.

## Prerequisites

1. A single `Company` entry was provided by the orchestrator.
2. `careers_url` is set (non-null).

If any check fails, stop immediately. Tell the orchestrator which prerequisite is missing.

## Inputs

- **Company entry:** `Company` — see [`references/company.md`](../../../references/company.md). Fields used by this skill: `name`, `careers_url`, `ats_type`, `ats_url`, `scan_filter`.

**Known response shapes:**

- **Greenhouse:** `{ jobs: [{ id, title, location: { name }, absolute_url, content, updated_at }] }`
- **Lever:** `[{ id, text, hostedUrl, description, createdAt, categories: { location } }]`
- **Ashby:** `{ results: [{ id, title, location, jobUrl, descriptionHtml, publishedAt }] }`
- **SmartRecruiters:** `{ content: [{ id, name, location: { city, country }, ref, releasedDate }] }`
- **Recruitee:** `{ offers: [{ id, title, city, country, url, created_at }] }`
- **BambooHR:** `[{ id, title, location, department, url }]`

## Execution

### Path A — ATS API (preferred)

If `ats_type` is `greenhouse`, `lever`, `ashby`, `smartrecruiters`, `recruitee`, or `bamboohr` and `ats_url` is set:

1. Fetch `ats_url` using WebFetch.
2. Parse response into job entries using the known shape for that provider.
3. If the API call fails or returns no jobs → fall through to Path B.



### Path B — Playwright (fallback)

If `ats_type` is `workday`, `icims`, `taleo`, `successfactors`, `teamtailor`, `rippling`, `jobvite`, `playwright-only`, or if Path A failed:

1. Navigate to `careers_url` using Playwright.
2. Locate job listing elements — look for repeated link patterns containing role titles, department, and location.
3. Extract: title, url, location, department if available.
4. Do not scrape full job descriptions in this pass — the listing URL is sufficient for downstream evaluation. -->

## Output format

Return a JSON array of `Job` entries — one per open listing found. See [`references/job.md`](../../../references/job.md) for the full schema.

- Generate `id` as `{company-slug}-{role-slug}`: both lowercase, hyphenated, no special characters.
- `description` may be empty string if Path B was used — that is acceptable.
- `posted_at` may be null if not available from the source.
- All pipeline fields (`score`, `output_generated`, `skipped`) must be set to their default values as defined in the schema.
- Deduplicate: omit any listing with the same title + company as another entry.
- **scan_filter:** If the company entry has a non-null `scan_filter`, drop any listing whose title and description do not contain the filter string (case-insensitive). This handles parent/shared boards where the ATS slug belongs to a different company.

Return an empty array `[]` if no listings are found — do not error.

**Critical rule:** Do NOT write to `data/` directly. Return output; let the orchestrator append entries to `jobs.json`.
