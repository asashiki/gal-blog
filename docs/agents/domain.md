# Domain Docs

## Before exploring

- Read root `CONTEXT.md` when present.
- Read relevant ADRs under `docs/adr/` when present.
- Proceed silently when these files do not exist; domain-modeling workflows create them when needed.

## Layout

This is a single-context repository:

```text
/
├── CONTEXT.md
├── docs/adr/
└── src/
```

## Vocabulary

Use domain terms as defined in `CONTEXT.md`. Avoid synonyms that the glossary explicitly rejects. If a needed concept is absent, reconsider the wording or note the gap for domain modeling.

## ADR conflicts

Explicitly surface any conflict with an existing ADR instead of silently overriding the decision.
