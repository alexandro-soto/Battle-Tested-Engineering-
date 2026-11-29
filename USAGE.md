# How to use this library

This is an **advisory reference**, not a system prompt to dump on an agent.

The correct way to use it is:

1. Give the agent this repository **and** the target project
2. Force it to run an assessment first
3. Review the assessment yourself
4. Only then approve specific methods or pilots

Never just say “build” or “use these methods.”

---

## A. Project already underway

**Goal:** Reduce friction without disrupting delivery.

### Recommended prompt

```text
You have access to two repositories:
1. This engineering methods library
2. The target project repository

Follow project-assessment.md strictly.

Your job right now is assessment only.
Do not modify any files, create infrastructure, or implement recommendations.

Produce the full set of deliverables defined in project-assessment.md:
- Executive summary
- Assessment matrix for all methods (Adopt now / Pilot / Defer / Do not adopt / Already sufficient)
- Evidence and justifications
- Current vs proposed workflow
- Phased roadmap with explicit non-goals
- Questions and uncertainties for me

Prioritize reliability and low disruption. Bias toward “Already sufficient” and “Defer” unless there is clear, evidenced friction.

Wait for my approval before doing anything else.
```

After you review the assessment, you can approve specific pilots (usually 1–2 methods maximum).

---

## B. Fresh project (greenfield)

**Goal:** Establish a strong foundation early so agents remain effective as the codebase grows.

### Recommended prompt

```text
You have access to this engineering methods library.
We are starting a new project.

First, run a lightweight assessment against the problem domain, constraints, and risk profile I provide.

Propose only the foundation methods we should establish on day 0.
Prioritize in this order unless the assessment shows otherwise:
1. Environment as constraint
2. Automated verification
3. Persistent instructions (kept short)
4. Closed-loop improvement + Friction reporting

Do not start building product features or scaffolding large process yet.
Present the foundation plan and wait for my explicit approval.
```

Once the foundation is approved, you can expand the assessment and selectively adopt additional methods as the project matures.

---

## Core rules (apply to both cases)

- Assessment before implementation
- Human approval required for consequential changes
- Prefer deterministic constraints over more prose
- Prefer small pilots over large process changes
- Update the assessment and method cards with real outcomes (this is how the library stays useful)

If an agent skips the assessment or starts implementing freely, stop it and restart with one of the prompts above.
