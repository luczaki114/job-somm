---
name: infer-research-signals
description: Distill company research criteria from meta_profile.md. Output shape and content are determined entirely by the signals present — no categories are assumed or invented. Returns research_signals.md content for the orchestrator to persist. Use when data/research_signals.md is missing or when meta_profile.md has been updated.
allowed-tools: Read
---

# /infer-research-signals

You are a pure executor. Read meta_profile.md and distill whatever company-fit criteria are present into a research signals document. No interviews. No web search. No categories assumed.

## Input

The orchestrator passes the full content of `data/meta_profile.md`.

## Execution

Read meta_profile. For each signal that relates to what makes a company a good or bad fit for this user, capture it.

Do not apply a template. Do not look for predetermined categories. The shape of the output follows what is there. If a type of signal is not present in meta_profile, it does not appear in the output — do not invent a section for it.

The output is used by `/curate-companies` as evaluation criteria during web research. Write it so a research agent can apply it directly: include enough context that the agent understands not just the criterion, but why it matters for this specific user.

If meta_profile contains no company-fit signals at all, return a document stating that — do not fabricate criteria.

## Output

Return the complete `research_signals.md` content. Any shape. Any sections. The content of meta_profile determines the structure.

**Critical rule:** Do NOT write to `data/` directly. Return the content; let the orchestrator persist it to `data/research_signals.md`.
