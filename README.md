# Battle-Tested Engineering Methods

Unofficial, vendor-neutral AI-native engineering reference library.  
Inspired by practical high-velocity agent work (including Lauren Tan / poteto’s approach) and earlier Uber engineering writing.

These are **advisory methods**, not mandatory rules.  
Company standards and project requirements always take precedence.

---

## How to use this library

**Do not** just give an agent this repo + a project and say “build.”

The correct workflow is:

1. Give the agent **this library** and the **target project**
2. Force it to run an **assessment first**
3. You review the assessment
4. You approve specific methods or small pilots only

Full instructions and copy-paste prompts are here:

### → [USAGE.md](USAGE.md)

It covers both cases clearly:

- **A. Project already underway** — assess first, minimize disruption, pilot only high-ROI gaps
- **B. Fresh project** — establish a strong foundation early (Environment as constraint + Verification first)

---

## Start here

- New to the library? Read [USAGE.md](USAGE.md)
- Running an assessment? Use [project-assessment.md](project-assessment.md)
- Looking for individual practices? See the methods below

## Methods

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

[Sources and limitations](sources.md)
