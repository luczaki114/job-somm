# Job

Schema for entries in `data/jobs.json`.

## Fields

| Field | Type | Nullable | Description |
|---|---|---|---|
| `id` | string | no | Unique identifier — `{company-slug}-{role-slug}`, lowercase hyphenated, no special characters |
| `title` | string | no | Job title as listed by the company |
| `company` | string | no | Company display name |
| `company_slug` | string | no | Lowercase hyphenated company name |
| `url` | string | no | Direct URL to the job listing |
| `posted_at` | string | yes | ISO date the listing was posted (`YYYY-MM-DD`). `null` if not available from source |
| `score` | integer | yes | Evaluation score 1–10. `null` if not yet evaluated |
| `output_generated` | boolean | no | `true` if a CV or cover letter have been generated for this listing |
| `skipped` | boolean | no | `true` if manually excluded from the pipeline |

## Field values

**`score`** — range: 1–10.

## Example

```json
{
  "id": "acme-corp-senior-frontend-engineer",
  "title": "Senior Frontend Engineer",
  "company": "Acme Corp",
  "company_slug": "acme-corp",
  "url": "https://boards.greenhouse.io/acme/jobs/123",
  "posted_at": "2026-05-01",
  "score": null,
  "output_generated": false,
  "skipped": false
}
```
