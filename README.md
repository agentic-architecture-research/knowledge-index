# Knowledge Index

A **Knowledge Index** is an agent-authored, agent-maintained context map for a repository.

Its purpose is to help future agents understand what parts of a repository matter for a task without blindly reading unrelated files.

This repo is research-first. It does not define a production implementation yet. It defines the theory, vocabulary, artifact shape, lifecycle, and open research questions for knowledge indexes as part of agentic software-building systems.

## Core Claim

Agents should not rediscover a repository from scratch every time they receive a task.

Blind repo discovery creates unnecessary token cost, weak context selection, and hidden planning inside execution.

A knowledge index gives agents a maintained map of the repo so they can start from relevant context instead of random exploration.

## What This Repo Covers

- why knowledge indexes are needed
- what a knowledge index is
- how agents should author and maintain indexes
- how indexes should be updated to avoid staleness
- what a flexible artifact shape might look like
- what questions remain open for future research

## What This Repo Does Not Cover Yet

This repo does not yet define:

- a CLI
- a strict JSON schema
- a validator
- an implementation
- a production indexer
- a complete automation workflow

Those may come later.

At this stage, the goal is to define the research language clearly before turning the idea into tooling.

## Working Definition

A knowledge index is an agent-authored context artifact that maps the meaningful areas, files, modules, conventions, task routes, and uncertainty inside a repository so future agents can load only the context needed for bounded work.

## Design Stance

The index should be structured enough to be useful, but not so strict that it removes agent judgment.

It should leave room for expression, interpretation, and project-specific conventions.

The goal is not to make every repo look the same.

The goal is to help agents avoid blind context gathering.
