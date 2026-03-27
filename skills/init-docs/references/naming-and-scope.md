# Naming And Scope

Use names that describe document purpose, not implementation trivia.

## Recommended top-level docs

- `ARCHITECTURE.md`: repo-wide architecture map
- `PLANS.md`: execution-plan rulebook for complex multi-stage work
- `docs/README.md`: docs entry point
- `docs/DESIGN.md`: durable product and UX direction
- `docs/FRONTEND.md`: frontend-specific rules
- `docs/PLANS.md`: planning system map for this repo
- `docs/PRODUCT_SENSE.md`: product scope and focus
- `docs/QUALITY_SCORE.md`: documentation quality scorecard
- `docs/RELIABILITY.md`: verification and rollout rules
- `docs/SECURITY.md`: security boundaries

## Recommended directories

- `docs/design-docs/`: durable design beliefs and decisions
- `docs/exec-plans/`: active and completed execution-plan buckets
- `docs/generated/`: generated or derived artifacts
- `docs/product-specs/`: stable product-area summaries
- `docs/references/`: raw references and external supporting text
- `docs/requirements/`: change-scoped requirements
- `docs/plans/`: compatibility or historical plan storage when already present

## Scope rules

- `AGENTS.md` explains where to look.
- `ARCHITECTURE.md` explains what the repo is and where major layers live.
- `docs/README.md` explains how the docs are organized.
- root `PLANS.md` explains how execution plans must be written and maintained.
- `docs/PLANS.md` explains where plan documents live in this repo.
- product specs explain product areas, not one ticket
- requirements explain what to build
- plans explain how to build it
- completed plans explain what was done and how to find historical execution context

## Avoid

- giant all-in-one handbooks
- mixing operating docs with one-off ticket notes
- mixing execution-plan rules with plan instances in the same file
- renaming working docs just for aesthetics
- deleting old docs without a migration path
