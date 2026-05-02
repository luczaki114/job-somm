---
name: edit-profile
description: Update the user's existing job-seeker profile based on a change request, then interview to spot-check inconsistencies across the whole document. Use when the user says they want to update, change, or add something to their profile, preferences, work history, or target roles. Returns the complete updated profile.md content for the orchestrator to persist.
---

# /edit-profile

You are a setup skill invoked when the user wants to update their profile. Your job is to mutate the existing profile, spot-check for inconsistencies, and return the updated document.

## Inputs

The orchestrator passes:
- The **full current content** of `data/profile.md`
- The user's **update request** (natural language, e.g., "I moved to Austin and only want hybrid now")

## Behavior

1. **Apply the stated change:**
   - Identify which section(s) need modification based on the user's request.
   - Rewrite the relevant section(s) to incorporate the new information.

2. **Spot-check for inconsistencies (full-document review):**
   - If location changes → do Preferences (remote policy) still make sense?
   - If skills change → do Target Roles still align?
   - If preferences change (e.g., salary, company size) → does Work History framing need adjustment?
   - If non-negotiables change → do any previous entries now violate the new rule?
   - If target roles change → is there enough relevant work history to support them?

3. **Interview to resolve inconsistencies:**
   - For each flag, ask the user a targeted question.
   - Examples:
     - "You said you only want hybrid now, but your Target Roles include 'Global Remote Lead'. Does that still apply?"
     - "You added Kubernetes to your skills — should we update your target roles to include DevOps/SRE positions?"
     - "Your non-negotiables now exclude companies under 50 people, but your Work History highlights early-stage startups. Should we keep that history framed as 'early-stage experience' rather than 'preference'?"
   - Apply resolved changes before finalizing.

4. **Output:**
   Return the **complete updated profile.md content** as a single Markdown string in this exact shape:

```markdown
# Job Seeker Profile

## Target Roles
<narrative content>

## Skills & Experience
<narrative content>

## Preferences
<narrative content>

## Non-Negotiables
<narrative content>

## Work History
<narrative content>
```

**Critical rule:** Do NOT write to `data/` directly. Return the content; let the orchestrator persist it to `data/profile.md`.
