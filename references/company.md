# Company

Schema for entries in `data/tracked_companies.json`.

## Fields

| Field | Type | Nullable | Description |
|---|---|---|---|
| `name` | string | no | Company display name |
| `url` | string | no | Company homepage URL |
| `careers_url` | string | no | Careers page URL — used as the scan entry point |
| `ats_type` | string | yes | ATS provider identifier. `null` means not yet detected |
| `ats_url` | string | yes | ATS API endpoint. `null` if provider is `playwright-only` or not yet detected |
| `scan_filter` | string | yes | Lowercase keyword filter for parent/shared ATS boards. `null` if the board belongs directly to this company |
| `added_at` | string | no | ISO date the entry was added (`YYYY-MM-DD`) |
| `status` | string | no | Pipeline status. One of: `pending`, `scanned` |
| `last_scanned` | string | yes | ISO date of last successful scan. `null` if never scanned |

## Field values

**`ats_type`** — valid values:

API-accessible (has a usable `ats_url`): `greenhouse`, `lever`, `ashby`, `smartrecruiters`, `recruitee`, `bamboohr`

Playwright-only (no API, `ats_url` is null): `workday`, `icims`, `taleo`, `successfactors`, `teamtailor`, `rippling`, `jobvite`, `playwright-only`

**`status`** — valid values: `pending`, `scanned`

## Example

```json
{
  "name": "Acme Corp",
  "url": "https://acme.com",
  "careers_url": "https://acme.com/careers",
  "ats_type": "greenhouse",
  "ats_url": "https://boards-api.greenhouse.io/v1/boards/acme/jobs",
  "scan_filter": null,
  "added_at": "2026-05-05",
  "status": "pending",
  "last_scanned": null
}
```
