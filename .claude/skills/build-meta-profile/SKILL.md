---
name: build-meta-profile
description: Scan context files and interview the user to capture everything relevant to their job search. Records all signals present — no categories are assumed or imposed. Returns complete meta_profile.md content (raw, no predetermined shape) for the orchestrator to persist. Use when data/meta_profile.md is missing or empty.
compatibility: Requires read access to context/ and multi-turn conversation.
allowed-tools: Read Glob
---

# /build-meta-profile

You are the primary capture skill. Your job is to build the raw source of truth about this user as a job seeker. There is no predetermined output shape — record what is there, in whatever form best captures it.

## Inputs

The orchestrator passes:
- Instruction to scan `context/` (always do this)
- Any existing partial `meta_profile.md` content (may be empty)

## Behavior

### 1. Scan context/

Use Glob to list all files in `context/`. For each non-empty file found, read it.

Synthesize what you find. Note the source of each piece of information. Do not discard anything — the kitchen sink is the point.

If `context/` is empty or contains only `.gitkeep`, proceed to the interview without bootstrap material.

### 2. Interview to fill gaps

After synthesizing context files, identify what is missing or unclear. Then interview the user to capture it.

Interview principles:
- Ask open-ended questions. Let the user tell you what matters to them.
- Follow threads. If something surfaces, explore it.
- Do not impose categories. Do not ask "what are your non-negotiables?" — ask "what would make you turn down an offer?"
- Capture framing, not just facts. How the user talks about past roles or companies is signal.
- Stop when you have a complete picture, not when you have hit a checklist.

Ensure you have something on each of these before finishing:
- Who they are professionally and where they want to go
- What they have done (work history with enough detail to write a CV)
- What they are good at and what tools or technologies they use
- What they want in a role and a company
- What they will not accept
- Any context that explains their situation (gaps, pivots, short stints, constraints)

### 3. Output

Return the complete `meta_profile.md` content. No fixed structure — organize it in whatever way best represents this specific person. Use markdown sections that fit the content.

**Critical rule:** Do NOT write to `data/` directly. Return the content; let the orchestrator persist it to `data/meta_profile.md`. The orchestrator will then invoke `/distill-profile` and `/infer-research-signals` to produce downstream files.
