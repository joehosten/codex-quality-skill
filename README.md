# Quality Pass

This repository is a local standalone Codex skill by `joehosten`.

## Install

Install directly from this repository with Codex's GitHub skill installer:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo joehosten/codex-quality-skill \
  --path . \
  --name quality-pass
```

Then restart Codex to pick up the new skill.

For local development, you can also symlink this repository into your Codex skills directory:

```bash
ln -s /path/to/codex-quality-skill ~/.codex/skills/quality-pass
```

Then restart Codex after creating the symlink.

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
