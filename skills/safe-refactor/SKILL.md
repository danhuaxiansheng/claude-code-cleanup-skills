---
name: safe-refactor
description: Behavior-preserving structural edits (extract, merge, move ownership) with verification before and after. When the user wants to drop compatibility, thin wrappers, or dead paths, use code-necessity-cleanup instead.
---

# Safe refactor

Define behavior-preservation boundary and establish verification before structural edits.

- Keep feature changes outside refactor.
- Move one ownership boundary at a time.
- Preserve public interfaces, failure behavior, ordering, and compatibility unless explicitly scoped.
- Keep intermediate states buildable and testable.
- Avoid dependency or configuration growth without correctness need.

保行为搬家用本技能。用户明确「不要兼容／砍薄壳／意义不大／清死代码」时改用 `code-necessity-cleanup`。

Run same proof after change. Stop when behavior matches and requested structure is achieved.
