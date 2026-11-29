# Automated verification

## Principle and practical application

Use appropriate unit, integration and end-to-end tests, lint, type checks, builds and security checks. Require evidence of execution. Prefer verification artifacts (screenshots, video, property results, formal proofs) over agent claims of correctness. Independent agent review supplements deterministic checks and human acceptance. Bias token spend toward verification once agents are producing real changes. Feature maps and agent-drivable CLIs help agents exercise the product as a user would.

## When not to adopt

Match depth to project risk; do not use agent confidence as proof of correctness. Avoid verification theatre that does not catch real failures.

## Evaluation criteria

Track CI results, escaped defects, test coverage of critical paths, reproducible commands, and the ratio of verification tokens to generation tokens on agent-driven work.

## Adoption decision

Inspect the target project's existing workflow and evidence. Classify as adopt now, pilot, defer, do not adopt, or already sufficient. Describe the smallest useful change, prerequisites, risks and a rollback or exit condition. Obtain approval before implementation.

See [assessment framework](../project-assessment.md) and [sources](../sources.md).
