# Job Somm — Architecture Plan

> A job-hunter agent that acts as a sommelier: pairing the user with roles that fit them,
> then generating tailored applications to land the job.

---

## 1. Concept

The user boots Claude Code in this folder. Claude reads `CLAUDE.md`, understands the
project goal, checks the state of `data/`, and knows exactly where the user is in their
job search. It then guides them through the pipeline — or picks up where they left off —
without burning tokens on redundant regeneration.

---

## 2. Planner-Executor Architecture

```
Claude Code (CLAUDE.md)          PLANNER ONLY
│  Reads project state. Decides what to do next. Invokes skills.
│  Never executes detail work itself. Only writer to data/.
│
├── /build-profile                SETUP (special)
│   Receives: partial profile (may be empty)
│   Executes: interviews user, returns complete profile.md content
│   Planner persists → data/profile.md
│
├── /edit-profile                 SETUP (special)
│   Receives: full current profile + update request
│   Executes: mutates profile, spot-checks inconsistencies, returns updated content
│   Planner persists → data/profile.md
│
├── /curate-companies             EXECUTOR ONLY (leaf)
│   Receives: research brief + profile excerpt (from orchestrator)
│   Executes: web research → returns company entries
│   Planner persists → data/tracked-companies.yml
│
├── /evaluate-jobs                EXECUTOR ONLY (leaf)
│   Receives: batch of job entries + profile excerpt + rubric (from orchestrator)
│   Executes: scores each job → returns evaluations
│   Planner persists → data/jobs.yml (score + evaluation fields)
│
├── /generate-cv                  EXECUTOR ONLY (leaf)
│   Receives: job object + focused profile excerpt
│   Executes: outputs tailored CV. No decisions, no inference.
│   Planner persists → applications/<job-id>.md
│
└── /scan-jobs                    EXECUTOR ONLY (leaf) ⚠️ STUBBED
    Receives: a single company URL from tracked-companies.yml
    Executes: returns job listings for that company
    Planner persists → data/jobs.yml
    NOTE: This is the crux of business logic. Stub only. Define scope before building.
```

**Core rule:** The orchestrator is the only entity that writes to `data/`. Skills compute and
return structured output. The orchestrator decides what to persist. No skill may plan or decide scope.

---

## 3. Folder Structure

```
job-somm/
│
├── CLAUDE.md                     ← planner brain: boot logic, skill index,
│                                   profile protocol, scoring rubric,
│                                   open architecture questions board
│
├── context/                      ← USER writes here. Agent reads only when asked.
│   └── (cv.pdf, notes.md, etc.)    Drop zone for user-provided source material.
│
├── data/                         ← AGENT writes here. Never overwritten on load.
│   ├── profile.md                  Critical path. Triggers /build-profile if missing or empty.
│   ├── tracked-companies.yml       Agent-managed only. Human never touches.
│   └── jobs.yml                    Format TBD (see OQ-2). Includes eval fields.
│
├── applications/                 ← AGENT writes. USER consumes.
│   └── <job-id>.md                 One tailored CV per high-scoring job.
│
└── .claude/
    └── skills/
            ├── build-profile/SKILL.md
        ├── edit-profile/SKILL.md
        ├── curate-companies/SKILL.md
        ├── evaluate-jobs/SKILL.md
        ├── generate-cv/SKILL.md
        └── scan-jobs/SKILL.md      ← stub only
```

### Data Ownership Zones

| Folder          | Written by  | Read by            | Notes                          |
|-----------------|-------------|--------------------|--------------------------------|
| `context/`      | User        | Agent (when asked) | Do not read unless explicit    |
| `data/`         | Agent only  | Agent              | Cache — never regenerate       |
| `applications/` | Agent only  | User               | End-user deliverables          |

---

## 4. Boot Logic (state machine for CLAUDE.md)

On every session start:

```
1. Check data/profile.md
   └── MISSING or empty sections → invoke /build-profile. Skill interviews user and returns
       complete profile content. Orchestrator writes to data/profile.md.

2. Check data/tracked-companies.yml
   └── MISSING → soft prompt: "Run /curate-companies to build your company list."

3. Check data/jobs.yml
   └── MISSING → soft prompt: "Run /scan-jobs once companies are tracked." (stub)

4. Check data/jobs.yml for unevaluated entries (score: null)
   └── FOUND → suggest /evaluate-jobs

5. Check data/jobs.yml for high-scoring entries without a CV in applications/
   └── FOUND → suggest /generate-cv <job-id>

6. All populated → surface open architecture questions if relevant, then await instruction.
```

**Critical rules:**
- Never regenerate or overwrite existing `data/` files on load
- Never read `context/` unless the user explicitly asks
- `data/` is the cache — trust it

---

## 5. Data Schemas

### `data/profile.md` — Protocol (not schema)

Required sections. Content is narrative/freeform within each.

```markdown
# Job Seeker Profile

## Target Roles
## Skills & Experience
## Preferences
(location, remote, salary range, company size, culture)
## Non-Negotiables
## Work History
```

Profile is the critical path. Every skill reads a subset of it.

### `data/tracked-companies.yml`

```yaml
# Written by: planner only
# Read by: /scan-jobs, /evaluate-jobs

- name: Stripe
  url: https://stripe.com
  ats_url: https://stripe.com/jobs  # null if unknown
  added_at: 2026-05-01
  status: pending                   # pending | scanned | skipped
  last_scanned: null                # TODO (OQ-1): who sets this — /scan-jobs or planner?
```

### `data/jobs.yml` — Format TBD (see OQ-2)

Proposed shape (evaluation embedded, not a separate file):

```yaml
- id: stripe-backend-eng-001
  title: Backend Engineer
  company: Stripe
  url: https://stripe.com/jobs/123
  description: ...
  score: null          # null = unevaluated. Filled by /evaluate-jobs.
  evaluation: null     # narrative rationale from evaluator
  cv_path: null        # filled by planner after /generate-cv runs
  added_at: 2026-05-01
```

---

## 6. Context Packages Per Skill

Each skill receives only the profile sections it needs. Full profile is never injected.

| Skill                | Profile sections consumed                              |
|----------------------|--------------------------------------------------------|
| `/build-profile`     | Full profile (if partially filled)                     |
| `/edit-profile`      | Full current profile + update request                  |
| `/curate-companies`  | Target Roles, Preferences, Non-Negotiables             |
| `/evaluate-jobs`     | Target Roles, Non-Negotiables, Skills & Experience, Preferences |
| `/generate-cv`       | Full Work History, Skills & Experience, Target Role    |
| `/scan-jobs`         | None (reads tracked-companies.yml only)                |

---

## 7. Skill Behaviour Rules

### Executor skills (all skills)
1. Receive explicit inputs from the orchestrator (research brief, job batch, rubric, etc.)
2. Extract only the required profile sections (see table above)
3. Execute the task
4. Return structured output to the orchestrator

### Setup skills (`/build-profile`, `/edit-profile`)
1. Receive profile content (empty, partial, or full) from the orchestrator
2. Interview the user to build or mutate the profile
3. Return the complete profile.md content
4. Let the orchestrator persist to `data/`

### Leaf node skills (`/generate-cv`, `/scan-jobs`)
1. Open with a hard prerequisite check — fail fast if inputs are missing
2. No planning, no inference about missing data
3. Single responsibility: one input shape → one output shape

### All skills
- Check for required files at the top. If missing, stop and tell the planner what's needed.
- Do not write to `data/` directly. Return output; let the planner persist.

---

## 8. Scoring Rubric (placeholder)

`/evaluate-jobs` needs a consistent rubric to avoid score drift across runs.
To be defined in CLAUDE.md. Likely dimensions:

- Role match (title, seniority, responsibilities)
- Location / remote alignment
- Skills overlap
- Culture / values signals
- Non-negotiables (automatic disqualifier if violated)

Score: 1–10. High-scoring threshold for CV generation: TBD (suggest ≥ 7).

---

## 9. Open Architecture Questions Board

These are unresolved. Revisit with the user as relevant work surfaces.
**Do not resolve autonomously — ask first.**

### OQ-1: Planner-writes rule for bulk data
- **Default:** planner is the only writer to `data/`
- **Question:** Does this hold for bulk output (e.g. scan-jobs returning hundreds of jobs)?
  A staging-file pattern may be needed for large payloads.
- **Revisit when:** implementing `/scan-jobs`

### OQ-2: YAML vs JSON for machine-generated data
- **Default:** YAML (`tracked-companies.yml`)
- **Question:** Is YAML the right format for agent-only, potentially high-volume files?
  YAML's human-readability advantage is reduced if humans never edit it.
- **Revisit when:** `jobs.yml` format is defined / data volume becomes concrete

### OQ-3: `context/` folder read strategy
- **Default:** do not read `context/` unless the user explicitly asks or a skill is instructed to.
- **Question:** Should `/build-profile` auto-scan `context/` for CVs, notes, or LinkedIn exports to pre-populate answers before interviewing?
- **Revisit when:** implementing `/build-profile` or when user drops files into `context/`

---

## 10. Build Order

1. **`CLAUDE.md`** — state machine, profile protocol, scoring rubric, OQ board
2. **`/build-profile`** + **`/edit-profile`** — setup skills, no dependencies
3. **`data/` schema stubs** — empty `tracked-companies.yml`, `profile.md` template
4. **`/evaluate-jobs`** — pure reasoning executor, needs profile
5. **`/generate-cv`** — pure generation executor, depends on profile + evaluation
6. **`/curate-companies`** — web research executor, needs profile brief from orchestrator
7. **`/scan-jobs`** — last, most complex, define scope before writing a single line

---

## 11. What `/scan-jobs` Needs Before Being Built

This skill is the crux of business logic and is explicitly deferred. Before implementing:

- Define max jobs per company (avoid unbounded scraping)
- Define keyword pre-filtering (reduce Playwright calls)
- Decide whether the skill processes one company or loops over the full list
- Resolve OQ-1 (bulk data write strategy)
- Resolve OQ-2 (jobs file format)
- Define the exact output contract the planner expects back

---

_Last updated: 2026-05-01_
