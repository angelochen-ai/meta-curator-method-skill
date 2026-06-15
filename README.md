# MetaCurator Method Skill

`meta-curator-method` is an agent skill for turning exhibition requirements into structured curatorial proposals.

It captures the MetaCurator workflow:

```text
Requirement input
-> A/B/C plan generation
-> Comparison and selection
-> Plan editing into edited_plan
-> Detailed proposal deepening
-> Final proposal report packaging
```

## What It Helps With

- Generate three strategy-distinct exhibition plans.
- Compare balanced, cost-first, and immersive approaches.
- Edit a selected plan while preserving the original A/B/C drafts.
- Deepen an edited plan into hall sections, exhibit devices, prompts, implementation notes, and risks.
- Package the detailed proposal into a final curatorial report.
- Keep outputs aligned with rule-backed evidence and explicit product boundaries.

## Repository Layout

```text
SKILL.md
evals/
  evals.json
```

## Local Use

To use it as a project-local Codex/agent skill, copy this repository or its `SKILL.md` into a skill directory such as:

```text
.agents/skills/meta-curator-method/SKILL.md
```

If you keep the eval prompts, place them at:

```text
.agents/skills/meta-curator-method/evals/evals.json
```

## Boundaries

This skill describes a curatorial method. It does not implement a backend, real RAG, a 2D/3D editor, real image generation, account systems, or PDF export.
