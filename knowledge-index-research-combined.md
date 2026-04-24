# Knowledge Index Research Repo Starter



---

# File: README.md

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


---

# File: thesis.md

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


---

# File: concepts.md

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


---

# File: artifact-shape.md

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


---

# File: lifecycle.md

# Lifecycle

## Lifecycle Claim

A knowledge index must be updated over time.

The index is not a one-time setup artifact.

If it is not maintained, it becomes stale. If it becomes stale, future agents may trust outdated context and make worse decisions.

Updating is therefore a key function of knowledge indexing.

## Creation

The first version of a knowledge index should usually be written by an agent.

The agent should inspect the repo, identify meaningful areas, and create an initial context map.

The first version does not need to be perfect.

It should make the repo easier for the next agent to understand.

## Use

Future agents use the knowledge index to avoid blind discovery.

They may use it to answer questions like:

- where should I start?
- what files are canonical?
- what module owns this behavior?
- what files should I avoid changing casually?
- what prior uncertainty has already been noticed?
- what context is probably enough for this task?

## Update

The index should be updated when repository understanding changes.

This may happen after code changes, structural changes, task discoveries, or agent review.

Updating should not be treated as optional cleanup.

It is part of keeping the context layer alive.

## Update Triggers

Agents should consider updating the index when:

- a new module is added
- a module is removed
- a file is moved or renamed
- a canonical file changes
- a public contract changes
- a task reveals a better route through the repo
- an old route becomes misleading
- an uncertainty is resolved
- a new uncertainty is discovered
- repeated agent confusion reveals a missing explanation
- a repo convention changes
- generated or derived files become important to future tasks

## Staleness Signals

An index may be stale when:

- indexed files no longer exist
- important files are missing from the index
- task routes point to outdated locations
- module descriptions disagree with current code
- future agents repeatedly ignore or correct the index
- the index describes behavior that tests no longer support
- the index contains uncertainty that has already been resolved
- the repo has changed significantly since the last index update

## Agent Update Behavior

When an agent completes a meaningful task, it should ask:

- did this task reveal new repo knowledge?
- did this task change module boundaries?
- did this task change canonical files?
- did this task make an existing task route better or worse?
- did this task resolve or create uncertainty?
- should future agents know what was discovered here?

If yes, the index should be updated.

## Not Every Change Requires an Update

The index should not be noisy.

Tiny local changes may not require index updates.

The goal is to preserve meaningful repo knowledge, not to log every edit.

## Human Review

Humans may review index updates, but they should not carry the full maintenance burden.

The system should assume agents are responsible for keeping the index useful.

Human review is a quality layer, not the primary maintenance mechanism.

## Rejection Behavior

If an agent receives a task and the index is insufficient, the agent should not silently expand scope forever.

It should be able to report:

- the index is missing relevant context
- the task route is stale
- the module boundary is unclear
- the required files are not identified
- human review is needed

This turns insufficient context into an explicit state instead of hidden guesswork.

## The Core Lifecycle Loop

```txt
Repository changes
  ↓
Agent detects meaningful context change
  ↓
Knowledge index is updated
  ↓
Future agents use the updated index
  ↓
New tasks reveal better repo understanding
  ↓
Index improves again
```

The value of the index comes from this loop.


---

# File: agent-authoring.md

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


---

# File: open-questions.md

# Open Questions

The current position is that agents should write and maintain knowledge indexes.

The open questions are not about whether agents should author the index.

The open questions are about how much structure, review, freedom, and automation the system should use.

## How much freedom should the agent have?

The index should leave room for interpretation, but too much freedom can make indexes inconsistent across repos.

The research question is how much structure helps without making the artifact too rigid.

## What should always be structured?

Some fields may need predictable structure.

Examples:

- module names
- canonical files
- update triggers
- task routes
- uncertainty markers

Other sections may work better as prose.

The boundary between structured data and expressive explanation needs research.

## When should an agent update the index?

Updating is central, but not every small change should trigger an update.

The system needs a way to distinguish meaningful context changes from noise.

## How should staleness be detected?

A stale index can mislead future agents.

Possible staleness signals include missing files, changed module boundaries, outdated task routes, and repeated agent confusion.

The research question is how much staleness detection should be automatic.

## How should uncertainty be represented?

Agents should not be forced to sound confident when they are unsure.

The index needs a way to preserve uncertainty clearly.

This may include labels like:

- inferred
- needs review
- likely canonical
- possibly deprecated
- unclear ownership

## Should the index optimize for humans or agents?

The primary consumer is another agent.

But the artifact should still be readable by humans.

This creates a tension between machine usefulness and human reviewability.

## How much detail is too much?

A knowledge index should reduce context load.

If it becomes too detailed, it becomes another large document that agents need to read.

The research question is how to keep the index useful without turning it into a second repo.

## Should the index be one file or many?

Small repos may only need one index.

Large repos may need root indexes, module indexes, and task-specific context packages.

The system should not force the same shape on every project too early.

## How should conflicts be handled?

Different agents may interpret the repo differently.

The system needs a way to handle conflicting index updates.

Possibilities include:

- human review
- confidence markers
- competing notes
- update history
- explicit disagreement sections

## How should indexes relate to task execution?

A future executor should use the index to load context.

But it should not blindly trust the index.

The research question is when an executor may read outside the index, and when it should reject the task for insufficient context.

## What is the minimum useful index?

The smallest useful index may only need:

- repo purpose
- important areas
- canonical files
- common task routes
- uncertainty

This needs validation through real agent workflows.
