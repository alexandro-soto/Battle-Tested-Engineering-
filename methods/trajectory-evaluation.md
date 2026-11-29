# Trajectory evaluation

## Principle and practical application

Evaluate observable execution traces as well as outputs: tool calls, permissions, test execution, standards compliance, side effects and unnecessary steps. Do not request hidden chain of thought.

## When not to adopt

Avoid excessive logging or capturing secrets and sensitive data.

## Evaluation criteria

Define behavioral pass/fail assertions; redact traces and retain only what is needed.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
