# Thesis

## Core Thesis

Agents should not discover a repository from scratch during task execution.

A repository should expose a maintained knowledge index that helps agents understand where relevant context lives, what files are canonical, what modules exist, and what previous agents have already learned.

The knowledge index turns repo understanding into a first-class artifact.

## The Problem

Most coding agents begin with weak context.

They inspect the file tree, open common files, search broad keywords, read nearby files, and infer architecture from scattered evidence.

This creates several problems:

- agents waste tokens reading irrelevant files
- agents miss the actual source of truth
- agents infer architecture from incomplete evidence
- agents duplicate discovery work across tasks
- agents silently expand scope during execution
- agents mix planning, discovery, and implementation

This weakens bounded execution.

An agent asked to complete a narrow task should not also have to reconstruct the repository architecture.

## Research Claim

A knowledge index can reduce context waste by separating repo understanding from task execution.

The index becomes a reusable context layer.

Future agents can use it to decide what to read, what to ignore, what to question, and when to reject a task for insufficient context.

## Relationship to Atomic Tasks

Atomic tasks depend on bounded execution.

A task is only meaningfully bounded if the agent knows:

- what the task is
- what context is relevant
- what authority it has
- what validation applies
- when it should stop

The knowledge index supports the context side of that boundary.

It does not replace task decomposition. It helps task decomposition and execution avoid unnecessary repo exploration.

## Not Documentation in the Traditional Sense

A knowledge index is not a normal README.

Traditional documentation is usually written for humans.

A knowledge index is primarily written for agents, while remaining human-reviewable.

The main consumer is another agent that needs to decide what context to load for a task.

## Human Role

Humans should not be expected to manually maintain every index detail.

That would turn the knowledge index into another documentation burden.

Humans should mostly:

- define the high-level intent
- review generated indexes
- correct wrong assumptions
- approve conventions when needed
- decide what level of strictness is acceptable

## Agent Role

Agents should usually:

- create the index
- update the index
- detect possible staleness
- identify meaningful repo areas
- describe task routes
- flag uncertainty
- preserve useful context for future agents

## Updating Is Central

A stale index is dangerous.

If an index is not updated, future agents may trust outdated context and make worse decisions.

For that reason, updating the index is not a side feature.

Updating is one of the core functions of knowledge indexing.

A knowledge index is only useful if it can evolve with the repository.
