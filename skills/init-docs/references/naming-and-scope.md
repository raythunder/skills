# Naming And Scope

Use names that describe document purpose, not implementation trivia.

## Recommended top-level docs

- `ARCHITECTURE.md`: repo-wide architecture map
- `docs/README.md`: docs entry point
- `docs/DESIGN.md`: durable product and UX direction
- `docs/FRONTEND.md`: frontend-specific rules
- `docs/PLANS.md`: planning system map
- `docs/PRODUCT_SENSE.md`: product scope and focus
- `docs/QUALITY_SCORE.md`: documentation quality scorecard
- `docs/RELIABILITY.md`: verification and rollout rules
- `docs/SECURITY.md`: security boundaries

## Recommended directories

- `docs/design-docs/`: durable design beliefs and decisions
- `docs/exec-plans/`: active and completed execution buckets
- `docs/generated/`: generated or derived artifacts
- `docs/product-specs/`: stable product-area summaries
- `docs/references/`: raw references and external supporting text
- `docs/requirements/`: change-scoped requirements
- `docs/plans/`: compatibility or historical plan storage when already present

## Scope rules

- `AGENTS.md` explains where to look.
- `ARCHITECTURE.md` explains what the repo is and where major layers live.
- `docs/README.md` explains how the docs are organized.
- product specs explain product areas, not one ticket
- requirements explain what to build
- plans explain how to build it

## Avoid

- giant all-in-one handbooks
- mixing operating docs with one-off ticket notes
- renaming working docs just for aesthetics
- deleting old docs without a migration path
