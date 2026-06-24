# Quality Pass

This repository is a local standalone Codex skill by `joehosten`.

It provides two review scopes:

- `unpushed-changes`
- `full-codebase`

The skill performs a rigorous quality pass focused on:

- security
- professional code quality and maintainability
- bugs and regressions
- performance

It always runs at least two passes. If a pass finds issues, the issues should be fixed and validated before running the next pass. A clean result is only final after two clean passes in a row.

## Files

- `SKILL.md`
- `agents/openai.yaml`
