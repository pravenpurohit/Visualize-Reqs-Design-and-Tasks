# Deferred SOP Improvements

This file collects improvement suggestions that were deferred during project execution. Deferred items are surfaced automatically at the start of each new project via the `sop-deferred-review.md` steering file.

## Lifecycle

1. **Added**: A lesson is assessed as Low impact during project execution → added here with full context
2. **Surfaced**: At new project start, the steering file reads this file and presents relevant items to the user
3. **Applied**: User approves → Kiro applies the change to the SOP, updates CHANGELOG.md, moves the entry to the "Applied Items Archive" section below with the date and target project
4. **Still Deferred**: User defers again → entry stays here with an updated "Last reviewed" date and the project that reviewed it
5. **Discarded**: User decides the item is not worth pursuing → entry moves to "Discarded Items Archive" with rationale

## Format

Each deferred entry:

```markdown
### D-{number}: {short title}
- **Source project**: {which project generated the suggestion}
- **Date deferred**: {YYYY-MM-DD}
- **Last reviewed**: {YYYY-MM-DD, project name} (updated each time it's surfaced and re-deferred)
- **Category**: {process-gap | better-pattern | missing-template | thoroughness-adjustment | new-edge-case}
- **Suggestion**: {what to change in the SOP}
- **Rationale**: {why it was suggested}
- **Why deferred**: {why it wasn't applied immediately}
- **Affected SOP files**: {list of files that would change}
```

## Deferred Items

_No deferred items yet._

---

## Applied Items Archive

_Items that were deferred and later applied. Kept for audit trail._

---

## Discarded Items Archive

_Items that were reviewed and intentionally not applied. Kept for audit trail with rationale._
