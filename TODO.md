# TODO

Project-level backlog. Items that need doing but aren't blocking current work.

---

- [ ] **Rewrite `detect-ats` skill as a local script.** The skill is fully deterministic — URL pattern matching, page fetch, web search fallback — and doesn't benefit from an LLM at runtime. Should be a standalone script (e.g. `scripts/detect-ats.js`) that reads `tracked_companies.json`, runs the detection steps, and writes results back. The current SKILL.md can stay as the spec for the script's behavior. Script should support a periodic re-check mode. Add `ats_last_checked` date field to the company schema so the script knows when detection was last run per entry. Default behavior: **skip entries that already have `ats_type` and `ats_url` set** — do not overwrite existing detections. Re-fetch mode (e.g. `--recheck` flag or entries older than a threshold): re-run detection and overwrite. This resolves OQ-4 (ATS cache invalidation) — the threshold can be configured when the script is built. 
