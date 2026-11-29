# AI-native engineering: project assessment and adoption framework

## Objective
Act as lead software engineer and critical architect. Inspect the actual project repository and authorized company context/engineering standards repository. Establish current project phase, architecture, dependencies, existing agent instructions and skills, tests, CI/CD, security controls, delivery workflow, bottlenecks and risks. Cite paths and relevant lines; distinguish facts from assumptions and identify inaccessible information. Do not invent infrastructure.

This is an assessment, not an implementation request. Do not modify files, provision infrastructure, change permissions, install tools, or implement recommendations before human approval.

## Current working model
Evaluate whether agents can access both the context repository (company architecture, business rules, standards) and the project repository (application, tests, configuration). Verify how instructions are discovered and how the engineer tests and provides feedback. Preserve human control of consequential changes.

## Methods to assess
- [Context engineering](methods/context-engineering.md)
- [Environment as constraint](methods/environment-as-constraint.md)
- [Persistent instructions](methods/persistent-instructions.md)
- [Primary agent and subagents](methods/primary-agent-and-subagents.md)
- [Model and reasoning selection](methods/model-and-reasoning-selection.md)
- [Context and caching efficiency](methods/context-and-caching-efficiency.md)
- [Code-mode execution](methods/code-mode-execution.md)
- [Reusable skills](methods/reusable-skills.md)
- [Specification-driven skills](methods/specification-driven-skills.md)
- [Skill evaluation](methods/skill-evaluation.md)
- [Skill ablation](methods/skill-ablation.md)
- [Trajectory evaluation](methods/trajectory-evaluation.md)
- [Clean-room evaluation](methods/clean-room-evaluation.md)
- [Friction reporting](methods/friction-reporting.md)
- [Closed-loop improvement](methods/closed-loop-improvement.md)
- [Automated verification](methods/automated-verification.md)
- [Event-driven engineering](methods/event-driven-engineering.md)
- [Software factory](methods/software-factory.md)

For every method, classify:
- **Adopt now:** immediate, evidenced benefit with manageable cost.
- **Pilot:** plausible benefit but needs a bounded trial.
- **Defer:** worthwhile after a specific maturity milestone or dependency.
- **Do not adopt:** overhead exceeds benefit or creates unacceptable risk.
- **Already sufficient:** existing mechanisms meet the goal.

For each method report evidence, current practice, problem addressed, estimated effort and operational burden, risks, simpler alternatives, prerequisites, success metric and exit/rollback condition. Do not recommend new agents or infrastructure by default. Consider token budgets, platform support and security constraints.

When useful, also note where the practice currently sits on an environment-first spectrum: how much of the control lives in deterministic code/architecture/lints versus prose skills and instructions. Prefer pushing recurring judgment into the deterministic base when evidence supports it.

## Example workflow for substantial features
1. Human establishes business outcome, constraints and acceptance criteria.
2. Lead agent retrieves relevant context and examines existing architecture.
3. If useful, delegate bounded independent research to specialists; require evidence-backed findings.
4. Lead consolidates results, resolves contradictions and proposes architecture and implementation plan.
5. After approval, implement with a single agent or disjoint specialists with clear interfaces and isolated writes.
6. Execute deterministic checks and independent review when warranted; verify failures and permission boundaries.
7. Integrate, report evidence and unresolved risks, and obtain human acceptance.
8. Convert meaningful recurring friction into targeted documentation, skill, test or environment-constraint improvements.

For simple tasks, one agent is a valid default. Delegation is a decision, not a requirement.

## Skill lifecycle
Define a specification before complex reusable skills; keep instructions, scripts and fixtures versioned. Evaluate realistic prompts and expected outcomes, inspect observable traces, and compare with a no-skill baseline in fresh sessions where worthwhile. Record failures as regression cases and require review before publishing revisions. Prefer promoting frequent failures into deterministic checks. Avoid logging sensitive information or permitting autonomous permission changes.

## Required deliverables
1. Executive summary: current maturity, major constraints and top three highest-value improvements.
2. Evidence-based assessment matrix for all methods, with classifications and justifications.
3. Current workflow versus proposed workflow; identify what should remain unchanged.
4. Phased roadmap: immediate low-overhead changes, bounded pilots, later milestones and explicit non-goals.
5. For each pilot, define baseline, representative tasks, acceptance thresholds, cost/time budget, human approvals, rollback and stopping criteria.
6. List uncertainties and questions for the engineer. Separate observations from recommendations.
7. Provide a concrete proposal for which files, settings or processes would change only if approved.

Prioritize reliability, maintainability, security and delivery over sophisticated orchestration. A recommendation to retain the current workflow is valid. Do not implement anything yet.
