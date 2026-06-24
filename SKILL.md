---
name: quality-pass
description: Run a multi-pass quality review on either unpushed changes or the full codebase, checking security, code quality, bugs and regressions, and performance, then fix issues and re-run until there are two clean passes.
---

# Quality Pass

Use this skill when the user asks for a quality pass, review pass, polish pass, hardening pass, or similar repository review. This skill supports exactly two scopes:

- `unpushed-changes`: review changes that have not been pushed yet
- `full-codebase`: review the entire repository

If the user does not specify a scope, default to `unpushed-changes` when the repository is in Git and has local changes or unpushed commits. Otherwise default to `full-codebase`.

## Review Standard

The bar is extremely high. Review and fix with the mindset of a strong senior engineer who is optimizing for:

- security
- professional code quality, cleanliness, maintainability, and appropriate optimization
- bugs, regressions, and unintended behavior
- performance, including algorithmic efficiency, unnecessary work, and wasteful rendering or I/O

Prefer real improvements over cosmetic churn. Do not rewrite stable code without a concrete win.

## Scope Resolution

### `unpushed-changes`

Determine the review scope in this order:

1. If the current branch has an upstream, diff `HEAD` against `@{upstream}`.
2. Otherwise, diff against the merge base with `origin/main`.
3. If `origin/main` does not exist, use `origin/master`.
4. If no remote baseline exists, inspect the working tree plus the current branch commits and clearly state the fallback.

Include both committed unpushed work and uncommitted local changes when they are present.

### `full-codebase`

Review the repository broadly, but spend the most time in high-risk or high-churn areas first. Read enough surrounding code to understand behavior before changing anything.

## Required Workflow

Follow this loop every time:

1. Run pass 1 over the selected scope.
2. If pass 1 finds issues, fix them, validate them, and then run another pass on the affected scope.
3. If a pass finds no issues, do one more independent confirmation pass before declaring success.
4. If the confirmation pass finds issues, fix them and run the pass again.
5. Finish only after at least two clean passes in a row, or when genuinely blocked.

This means:

- minimum of 2 passes total
- if the first pass is clean, still perform a second pass
- if any pass finds issues, fix first and then re-run

When doing the confirmation pass, vary the angle slightly instead of repeating the exact same skim. For example, focus one pass on correctness and regression risk and the next on architecture, edge cases, and performance hotspots.

## Execution Guidance

### During review

- inspect actual diffs for `unpushed-changes`
- inspect surrounding code and impacted call sites before changing anything
- prioritize high-severity issues first
- keep a short working list of findings and resolved items
- prefer targeted fixes with clear behavioral benefit

### When fixing

- implement the fix instead of only reporting it, unless the user explicitly asked for review only
- keep changes minimal, safe, and idiomatic for the codebase
- add or update tests when the repository has a fitting test location and the bug or regression risk justifies it
- avoid speculative refactors unrelated to the findings

### Validation

After each fix round, run the most relevant validation available, such as:

- targeted unit or integration tests
- lint or typecheck for touched code
- focused build or compile checks
- performance-sensitive checks or benchmarks when the change affects hot paths

If validation cannot run, say so explicitly and explain the remaining risk.

## Output Expectations

When reporting back to the user:

1. State the chosen scope: `unpushed-changes` or `full-codebase`.
2. State how the scope baseline was determined.
3. Summarize what was fixed.
4. State what validation ran.
5. State that the repository passed only after two clean passes in a row, or explain what blocked completion.

If the user asked for review-only output, list findings in severity order with file references, then clearly note that fixes were not applied.
