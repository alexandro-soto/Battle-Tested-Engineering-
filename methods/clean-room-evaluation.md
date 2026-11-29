# Clean-room evaluation

## Principle and practical application

Run tests in fresh sessions and isolated temporary workspaces with controlled context, fixtures, versions and permissions. Reset state between trials.

## When not to adopt

Full sandbox infrastructure may be unnecessary if fresh sessions and temporary fixtures suffice.

## Evaluation criteria

Check reproducibility and absence of leaked prior context or production side effects.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
