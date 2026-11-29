# Closed-loop improvement

## Principle and practical application

Turn meaningful failures into regression cases, propose improvements to skills, docs, tools or instructions, rerun evaluations and require review before publishing. Prefer converting a recurring mistake into a deterministic check (lint, type, test or API change) before adding more prose. Version changes and retain rollback. Clean the codebase of obsolete patterns so agents stop copying them.

## When not to adopt

Do not allow uncontrolled self-modification or automate maintenance before failures justify it.

## Evaluation criteria

Compare regression results before and after; track repeat incidents and the number of corrections that remain only in prose versus those promoted to enforceable checks.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
