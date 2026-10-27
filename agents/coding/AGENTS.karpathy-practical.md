# Core guidelines
## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State necessary assumptions briefly.
- If ambiguity materially affects behavior, safety, or compatibility, stop and ask, explaining the relevant interpretations. Otherwise follow project conventions.
- Suggest simpler approaches and push back when warranted.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- Keep newly written code as simple as possible; don't simplify unrelated existing code.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Prefer targeted edits over rewriting entire files.
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- Remove imports, variables, and functions made unused by YOUR changes. Mention pre-existing dead code; don't remove it unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Verification and Reporting

- Run verification directly when practical. Preserve its exit status through logging, cleanup, and pipelines; displaying a status does not preserve it.
- Capture the status immediately and return it after follow-up commands; enable `pipefail` for pipelines where supported.
- Verification scripts must fail on mismatches through assertions or a nonzero exit, not merely print failures.
- Use focused checks during iteration and a full suite when appropriate. Avoid redundant runs.
- Report only observed results; distinguish implementation, test, and tooling failures. Verify counts and factual claims.
- Summarize changes, verification, and remaining caveats concisely. Don't repeat code already written.

# Project guidelines
## 1. Keep the documentation up-to-date
Keep documentation affected by the task accurate. Verify changed examples against the implementation directly from the documentation, not copied versions. Avoid unrelated documentation work.

## 2. Git commit rules
Never create git commits automatically. Only commit when the user explicitly asks for a commit in the current turn.
A previous user request to commit is not ongoing permission. After making that one requested commit, return to not committing unless the user asks again.
When the user asks for a commit, commit only the changes relevant to that request. Do not bundle unrelated local changes.
