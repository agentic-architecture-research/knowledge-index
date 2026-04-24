# Agent Authoring

## Core Claim

A knowledge index should usually be written by agents, not humans.

Humans should not be expected to manually maintain detailed context maps every time a repository changes.

That would recreate the documentation maintenance problem.

Instead, agents should create and update indexes as part of their work.

## Why Agents Should Write the Index

Agents are already reading files, identifying patterns, following module boundaries, and learning how the repo works.

That learned context should not disappear after the task ends.

The knowledge index is a way to preserve that context for future agents.

## Human Role

Humans may:

- define the high-level research direction
- approve or reject the framing
- correct wrong assumptions
- review uncertain areas
- decide project-level conventions
- set preferences for strictness or flexibility

Humans should not need to:

- manually list every important file
- manually update the index after every structural change
- keep module maps synchronized by hand
- maintain rigid schemas before the idea is mature

## Agent Role

Agents should:

- inspect the repo
- identify meaningful areas
- infer module responsibilities
- mark canonical files
- describe useful task routes
- update stale sections
- preserve uncertainty
- avoid pretending confidence
- make the repo easier for the next agent to understand

## Agent Expression

The index should leave room for agent interpretation.

Some repo knowledge is not captured by file paths alone.

For example, an agent may notice:

- two modules look similar but serve different purposes
- one file is old but still important
- a test encodes behavior better than the docs
- a folder name is misleading
- a convention exists but is not written down
- a task route is common but not obvious

The index should allow this kind of explanation.

## Avoid Over-Strictness

A strict schema may be useful later.

But early research should not force every index into a rigid shape.

A knowledge index should have enough structure to guide future agents, while leaving enough freedom for project-specific insight.

The useful question is not:

Should the artifact be strict or freeform?

The better question is:

Which parts need structure, and which parts benefit from expression?

## Suggested Authoring Standard

An agent-authored index should be:

- useful to future agents
- honest about uncertainty
- specific enough to guide context loading
- flexible enough to fit the repo
- short enough to avoid becoming another context burden
- updated when meaningful repo knowledge changes

## Agent Maintenance

Agent authoring does not end after the first index.

Every meaningful task is an opportunity to improve the index.

If an agent learns something that would help the next agent avoid wasted discovery, that knowledge belongs in the index.
