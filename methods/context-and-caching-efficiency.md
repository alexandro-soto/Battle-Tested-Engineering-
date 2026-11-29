# Context and caching efficiency

## Principle and practical application

Keep prompts, tools and retrieved context lean. Prefer stable, cacheable system instructions and small targeted retrieval over stuffing large histories. Measure token use and latency.

## When not to adopt

Do not over-optimize before the workflow is stable.

## Evaluation criteria

Track tokens per successful task, cache hit rates and latency.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
