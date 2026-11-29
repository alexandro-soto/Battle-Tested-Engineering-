# Event-driven engineering

## Principle and practical application

Trigger agent work from clear events (PR opened, CI failure, issue labeled, schedule) with bounded scopes and explicit success criteria. Prefer event-driven over always-on agents when possible.

## When not to adopt

Avoid noisy triggers that generate more work than they save.

## Evaluation criteria

Track event-to-resolution time, false positives and human intervention rate.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
