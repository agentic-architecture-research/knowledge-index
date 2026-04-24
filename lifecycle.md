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
