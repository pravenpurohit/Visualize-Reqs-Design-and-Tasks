---
inclusion: auto
description: >
  SOP Deferred Improvements Review — automatically surfaces deferred SOP improvements
  from prior projects at session start. Triggers the apply/defer/discard workflow
  for each relevant item.
globs:
  - "**/*"
---

# SOP Deferred Improvements Review

## Trigger

At the **start of every new Kiro session** in a project that references the SOP, check `deferred-improvements.md` in the SOP repo for any items in the "Deferred Items" section.

## Behavior

### If deferred items exist:

1. Read all entries in the "Deferred Items" section
2. For each entry, assess whether the current project's context makes it relevant (same technology, same workflow patterns, same artifact types)
3. Present relevant items to the user in a concise summary:

```
SOP has {N} deferred improvement(s) from prior projects:

1. D-{number}: {short title} (from {source project}, {date})
   {one-line suggestion summary}

2. D-{number}: {short title} (from {source project}, {date})
   {one-line suggestion summary}

Want to review and apply any of these before we continue?
```

4. If the user says yes, for each item:
   - Show the full entry
   - Produce the concrete SOP diff (the exact file changes)
   - Ask: Apply / Defer (keep for next project) / Discard
   - **Apply**: Make the change to the SOP file(s), update CHANGELOG.md, move the entry from "Deferred Items" to "Applied Items Archive" with the date and current project name, commit and push
   - **Defer again**: Update the entry's "Last reviewed" field with today's date and current project name, commit
   - **Discard**: Move the entry to "Discarded Items Archive" with rationale, commit

5. If the user says no or "skip", proceed without changes. Do NOT ask again in the same session.

### If no deferred items exist:

Do nothing. Do not mention the deferred improvements file. Proceed silently.

### If deferred-improvements.md doesn't exist or is empty:

Do nothing. Proceed silently.

## One-Time Per Session

This check runs **once per session**, at the start. It does NOT re-trigger mid-session. If the user starts a new chat/session, it triggers again.

## Integration

This steering file works in conjunction with:
- `process-templates/lessons-learned-feedback.md` — defines how lessons get captured and assessed
- `deferred-improvements.md` — the storage file this steering file reads from
- `CHANGELOG.md` — updated when deferred items are applied
