# Claude Code Cleanup Skills

This repository is a Claude Code plugin-style skill collection.

Use the skills under `skills/` for:

- code necessity cleanup (wrappers, compatibility, dead exports)
- page-flow cleanup (SoT, defensive UI, lifecycle)
- safe refactor (behavior-preserving moves)
- copy-surface cleanup

Each skill is self-contained and should remain installable through the paths declared in `.claude-plugin/marketplace.json`.

Current skills: `code-necessity-cleanup`, `page-flow-cleanup`, `safe-refactor`, `copy-surface-cleanup`.
