# Domain Docs

This is a single-context repository.

## Before exploring

- Read root `CONTEXT.md` when it exists.
- Read relevant decisions under `docs/adr/`.
- If either is absent, proceed silently; domain-modeling creates them when
  terminology or architectural decisions are actually resolved.

## Layout

- `CONTEXT.md` contains the shared domain glossary and model.
- `docs/adr/` contains repository-wide architectural decisions.

Use glossary terms consistently in specifications, tickets, implementation,
and tests. Surface conflicts with existing ADRs rather than silently
overriding them.
