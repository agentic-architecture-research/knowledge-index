# Concepts

## Knowledge Index

A knowledge index is a maintained map of the repository for agents.

It explains what exists, what matters, where important context lives, and how future agents should approach common kinds of tasks.

It should be agent-authored and agent-maintained.

It should be human-reviewable.

## Indexer

An indexer is the agent or agent workflow responsible for creating, updating, and repairing the knowledge index.

The indexer is not just a file generator.

Its job is to interpret the repository and preserve useful context for future agents.

## Module Index

A module index is a focused knowledge index for one meaningful area of a repository.

A module could be a feature, package, service, domain area, folder, library, or subsystem.

Module indexes are useful when the root index becomes too broad.

## Context Package

A context package is the task-specific bundle of information prepared for an executor agent.

The knowledge index is long-lived.

The context package is short-lived.

The planner or context-loading agent can use the knowledge index to create a focused context package for a specific task.

## Canonical File

A canonical file is a file that future agents should treat as a source of truth for some part of the repo.

Examples may include:

- architecture notes
- public interfaces
- schemas
- route definitions
- configuration files
- service entry points
- tests that define expected behavior

The index should identify canonical files when possible.

## Task Route

A task route is a suggested path through the repo for a common kind of task.

For example:

- authentication bug
- API contract change
- UI copy update
- database schema update
- payment flow change

A task route does not need to be rigid.

It gives future agents a starting point.

## Stale Index

A stale index is an index that no longer reflects the repository.

Staleness can happen when:

- files move
- modules are added
- modules are deleted
- responsibilities change
- public contracts change
- tests move
- naming conventions change
- generated artifacts drift from real behavior

Staleness is one of the main risks of the knowledge-index approach.

## Uncertainty

The index should allow uncertainty.

Agents should be able to say:

- this file appears important
- this module may own this behavior
- this route needs human review
- this area may be deprecated
- this relationship is inferred, not confirmed

The index should not force false confidence.

## Expression

The index should not become a lifeless manifest.

Agents need room to explain why something matters.

Some useful knowledge is interpretive, not just structural.

The artifact should preserve that interpretation.
