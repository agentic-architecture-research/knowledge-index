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
