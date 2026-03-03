# Critic-Driven Iteration

## Purpose

This template describes the pattern of using critical self-review to improve artifacts iteratively. After producing an artifact, adopt a critic mindset to find weaknesses, then fix them before presenting. This is the single-perspective version of the Dual-Perspective Review — useful for quick iterations where the full critic/cheerleader/reconciliation protocol is overkill.

## When to Use

- You are producing a small or intermediate artifact (a single function, a config file, a short document section)
- The artifact does not drive major implementation decisions (those warrant the full Dual-Perspective Review)
- You want a quick quality pass without the overhead of the three-step protocol
- You are iterating rapidly and need to catch obvious issues between iterations
- You are fixing a specific problem and want to verify the fix addresses the root cause

## When NOT to Use (Use Dual-Perspective Review Instead)

- Completed requirements documents, design documents, or task plans
- Artifacts that will be presented at a review gate
- Documents that drive implementation decisions
- Anything the user will approve or reject as a formal gate

## How to Apply

### 1. Produce the Artifact

Write the artifact (code, config, document section, etc.) to the best of your ability.

### 2. Switch to Critic Mindset

Before presenting, review your own output as if you were a skeptical reviewer. Ask:

| Question | What You're Looking For |
|---|---|
| **Is this complete?** | Missing cases, unhandled edge conditions, gaps in coverage |
| **Is this correct?** | Logic errors, wrong assumptions, misunderstood requirements |
| **Is this clear?** | Ambiguous language, unclear naming, missing context |
| **Is this consistent?** | Contradictions with other artifacts, naming mismatches, style drift |
| **Is this minimal?** | Unnecessary complexity, over-engineering, scope creep |
| **Would this survive a code review?** | Obvious issues a teammate would flag |

### 3. Fix What You Find

For each issue identified:
- If the fix is straightforward, apply it immediately
- If the fix requires a design decision, note it as an open question for the user
- If the fix is out of scope, log it with a `[DEFERRED]` tag

### 4. Present the Improved Artifact

Present the artifact after applying fixes. You do NOT need to show the critic review itself — just deliver the improved result. If you found and fixed issues, optionally mention "I caught and fixed [brief description]" for transparency.

### 5. Iteration Limit

Apply at most 2 critic passes per artifact. If the artifact still has issues after 2 passes, present it with the known issues documented rather than iterating indefinitely. Diminishing returns set in quickly.

## Template

```markdown
## Critic Review Checklist for [INSERT OBJECTIVES]

### Artifact: [name/description]
- [ ] Complete — no missing cases or gaps
- [ ] Correct — logic and assumptions verified
- [ ] Clear — unambiguous, well-named, sufficient context
- [ ] Consistent — aligns with other artifacts at [INSERT PATH]
- [ ] Minimal — no unnecessary complexity
- [ ] Review-ready — would survive peer review

### Issues Found
1. [issue] → [fix applied / deferred / needs user input]

### Open Questions
- [any questions for the user]
```

## Placeholders

- `[INSERT PATH]` — Path to related artifacts for consistency checking
- `[INSERT OBJECTIVES]` — The objectives this artifact serves

## Cross-References

- `dual-perspective-review.md` (steering file) — The full three-step protocol for significant artifacts
- `thoroughness-bar.md` — Defines what "complete" and "correct" mean for each artifact type
- `incremental-task-review.md` — Uses critic-driven iteration as part of the task execution feedback loop
