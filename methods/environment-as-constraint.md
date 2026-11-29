# Environment as constraint

## Principle and practical application

Treat the codebase, architecture, APIs, directory layout, types and deterministic checks as the primary context and control surface for agents. Prefer making incorrect patterns hard or impossible to express over documenting the correct ones. Convert recurring agent mistakes into lint rules, type constraints, tests or API redesigns. Clean obsolete workarounds so they stop becoming examples. Keep prose (skills, instructions, comments) as the narrowest layer for residual judgment.

## When not to adopt

Do not over-constrain early prototypes or research code where exploration is the goal. Avoid rules that cannot be enforced mechanically or that create more friction than they remove.

## Evaluation criteria

Measure how often agents repeat previously corrected mistakes, the volume of review comments that could have been automated, and the share of changes that pass without human judgment on the constrained paths.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
