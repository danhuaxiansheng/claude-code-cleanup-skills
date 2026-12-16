# Claude Code Cleanup Skills

[Agent Skills](https://agentskills.io) for code cleanup: necessity cleanup, page-flow simplification, safe refactor, and copy-surface cleanup.

Most dead-code checks stop at "has zero references." Real cleanup often starts after that: wrappers that only forward calls, compatibility APIs kept for history, defensive branches that hide impossible states, stale defaults, duplicate state sources, and public surfaces nobody should depend on anymore.

This repository provides four small skills that help any AI coding agent and any human reviewer make those calls with evidence.

> **Breaking (0.2.0):** `necessary-code-audit` and `unused-code-audit` are merged into `code-necessity-cleanup`. Install and invoke the new name; old paths are not kept.

## Why Use This

Use these skills when you ask questions like:

- "Does this module really need to exist?"
- "This code is still called, but is it still necessary?"
- "Remove defensive code and meaningless wrappers."
- "Ignore backward compatibility for this cleanup."
- "Continue deep cleanup until the flow is simple."
- "Find what a normal unused-code audit would miss."
- "Move ownership without changing behavior."
- "Cut slogans and hint copy that only paper over unclear UI."

## The Four-Skill System

`code-necessity-cleanup` is the main entrypoint for structural cleanup.

It decides whether current code truly needs a file, export, wrapper, compatibility layer, fallback, default value, defensive branch, or public API — and proves zero-consumer dead code before deletion.

`page-flow-cleanup-audit` handles user-visible behavior.

It audits pages and feature flows by tracing state sources, queries, mutations, permissions, errors, duplicated calculations, and defensive UI.

`safe-refactor` preserves behavior while restructuring.

Use it for extract / merge / move ownership when the user did not ask to drop compatibility. If they want thin shells and legacy paths gone, switch to `code-necessity-cleanup`.

`copy-surface-cleanup` cleans copy crutches.

It removes slogans, hints, and secondary labels; when removing copy makes the task unclear, fix layout or control labels instead of adding crutches back.

## What Normal Unused Audits Miss

Normal unused-code tools can say:

```text
This function has callers.
Do not delete it.
```

These skills ask the next question:

```text
Do those callers actually need this function,
or can they call a simpler existing primitive directly?
```

That difference catches code like:

- `logoutInvalidator.onLogout()` that only calls `cache.clear()`
- `clearByPrefix()` that only exists because a wrapper exists
- `debug` config fields that no current caller uses
- `CacheStats` APIs that were public once but no longer serve product behavior
- `try/catch` blocks that silently hide corrupted state the team wants surfaced
- page stores and query caches that both claim to own the same remote fact

## What It Preserves

These skills are aggressive about meaningless code, but conservative about real constraints.

They should preserve:

- loading, empty, error, and permission states
- SSR and browser runtime constraints
- storage quota and platform availability checks
- external input boundaries
- valid nullable domain states
- deliberate UX fallbacks

## Repository Layout

```text
skills/
  code-necessity-cleanup/
    SKILL.md
    agents/openai.yaml
    scripts/find-unused-export-candidates.mjs
  page-flow-cleanup-audit/
    SKILL.md
    agents/openai.yaml
  safe-refactor/
    SKILL.md
    agents/openai.yaml
  copy-surface-cleanup/
    SKILL.md
    agents/openai.yaml
examples/
  used-but-unnecessary-cache-wrapper.md
```

## Installation

```bash
# Install all skills
npx add-skill danhuaxiansheng/claude-code-cleanup-skills

# Or install as a plugin collection in Claude Code
/plugin install danhuaxiansheng/claude-code-cleanup-skills
```

You can also copy the folders under `skills/` into any AI tool or coding-agent setup that can read skill-style instruction folders.

The skills are plain Markdown playbooks with optional metadata. They are not tied to one specific AI product.

For Codex-style local installs, copy the specific skill folders you want:

```text
skills/code-necessity-cleanup/
skills/page-flow-cleanup-audit/
skills/safe-refactor/
skills/copy-surface-cleanup/
```

## SkillsMP Discovery

This repository follows the common SkillsMP-compatible layout used by public agent-skill collections:

```text
claude-code-cleanup-skills/
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   ├── code-necessity-cleanup/
│   │   ├── SKILL.md
│   │   ├── agents/openai.yaml
│   │   └── scripts/find-unused-export-candidates.mjs
│   ├── page-flow-cleanup-audit/
│   │   ├── SKILL.md
│   │   └── agents/openai.yaml
│   ├── safe-refactor/
│   │   ├── SKILL.md
│   │   └── agents/openai.yaml
│   └── copy-surface-cleanup/
│       ├── SKILL.md
│       └── agents/openai.yaml
└── README.md
```

The GitHub repository should stay public and include skill-discovery topics such as:

```text
claude-skills
claude-code-skill
agent-skills
ai-skills
code-cleanup
dead-code
refactoring
technical-debt
```

SkillsMP indexes public GitHub repositories that expose `SKILL.md` files with `name` and `description` frontmatter. If a newly published skill does not appear immediately, wait for the next index refresh before changing the repository layout.

## Example Prompts

```text
Use code-necessity-cleanup on src/cache.
Do not preserve backward compatibility. Remove wrappers, stale public APIs,
unused config, and defensive branches that current code does not need.
```

```text
Use page-flow-cleanup-audit on this settings page.
Find duplicated state sources, defensive UI guards, stale query invalidation,
and compatibility branches that are no longer needed.
```

```text
Use safe-refactor to extract this helper into its own module
without changing behavior or dropping public APIs.
```

```text
Use copy-surface-cleanup on this panel.
Cut slogans and hint copy; if the task becomes unclear, fix layout
instead of adding the crutches back.
```
