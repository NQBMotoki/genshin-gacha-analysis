# Workspace Agent Customizations (`.agents/`)

This directory holds project-scoped rules and skills automatically discovered by Antigravity and compatible agent runtimes.

## Layout

- `rules/` — Concise, focused guidelines applied across the workspace (keep each file non-overlapping with root `AGENTS.md` and well within context budgets):
  - [`rules/domain-invariants.md`](rules/domain-invariants.md) — Architectural, mathematical, and domain constraints for `gga`.
- `skills/` — On-demand procedural runbooks (`skills/<skill-name>/SKILL.md`) to be added as project workflows mature (for example, adding/calibrating a benchmark team or updating upstream schemas).

## Maintenance Guidelines

1. Avoid duplicating instructions between `AGENTS.md` and `.agents/rules/*.md`.
2. Add a skill under `.agents/skills/<name>/SKILL.md` only when a multi-step project workflow is repeatable and backed by real commands/scripts in the repo.
3. Keep all files in UTF-8 with LF line endings.
4. Follow [AGENTS.md §7](../AGENTS.md) for internal documentation, independent Git history and backup checks. Shared rules must work without the private checkout.
