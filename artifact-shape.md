# Artifact Shape

## Purpose

This file describes a possible shape for a knowledge index.

It is not a strict schema.

The current research position is that knowledge indexes should have a recognizable structure while leaving room for agent expression.

The goal is not to standardize every detail too early.

## Root Knowledge Index

A root knowledge index should give future agents a useful starting map of the repository.

Possible sections:

```md
# Knowledge Index

## Repo Purpose

## Important Areas

## Canonical Files

## Module Map

## Task Routes

## Update Triggers

## Things Future Agents Should Know

## Uncertainty / Needs Review
```

## Repo Purpose

This section explains what the repo is for.

It should be short and useful.

The goal is not marketing copy.

The goal is to help future agents orient quickly.

## Important Areas

This section identifies the main areas of the repository.

It may describe folders, modules, packages, services, domains, or workflows.

Example:

```md
## Important Areas

- `src/auth/`: login, registration, token handling
- `src/payments/`: checkout flow and payment provider integration
- `docs/`: architecture and product notes
```

## Canonical Files

This section lists files that future agents should treat as especially important.

Example:

```md
## Canonical Files

- `README.md`: project overview
- `src/auth/schema.ts`: auth data shape
- `src/api/routes.ts`: public route definitions
```

## Module Map

This section describes how major repo areas relate to each other.

It can be structured or prose-based.

Example:

```md
## Module Map

The auth module owns identity and session behavior.

The API layer depends on auth middleware but should not duplicate auth rules.

The UI reads auth state through the client session provider.
```

## Task Routes

Task routes help future agents start from the right files.

Example:

```md
## Task Routes

### Login bug

Start with:

- `src/auth/controller.ts`
- `src/auth/service.ts`
- `tests/auth/login.test.ts`

Avoid changing:

- database schema files unless the task explicitly requires it
```

## Update Triggers

This section explains when the index should be updated.

Example:

```md
## Update Triggers

Update this index when:

- a new module is added
- a module responsibility changes
- a canonical file moves
- a public contract changes
- a common task route changes
```

## Things Future Agents Should Know

This section gives agents room to preserve useful interpretation.

Example:

```md
## Things Future Agents Should Know

The payment module has older code paths that still exist for migration reasons.

Do not assume all duplicate-looking payment helpers are safe to delete.
```

## Uncertainty / Needs Review

This section prevents false confidence.

Example:

```md
## Uncertainty / Needs Review

- The boundary between `billing` and `payments` is unclear.
- The older checkout tests may describe deprecated behavior.
- The route ownership for account deletion needs review.
```

## Module-Level Shape

A module index can use the same style but with narrower scope.

Possible sections:

```md
# Module Index: Auth

## Purpose

## Canonical Files

## Public Contracts

## Internal Conventions

## Common Task Routes

## Update Triggers

## Uncertainty / Needs Review
```

## Context Package Shape

A context package is different from the knowledge index.

It is generated for a specific task.

Possible shape:

```md
# Context Package

## Task

## Relevant Index Entries

## Files To Read

## Files To Avoid Unless Needed

## Known Constraints

## Validation References

## Stop / Reject Conditions
```

The context package should be smaller than the knowledge index.

The executor should receive only what is needed for the task.
