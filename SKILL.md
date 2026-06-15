---
name: meta-curator-method
description: Use this skill whenever the user asks to create, evaluate, compare, edit, deepen, package, or explain an exhibition plan, curatorial proposal, exhibition strategy, A/B/C plan options, visitor journey, exhibition narrative, hall sections, exhibit devices, or MetaCurator/元策展 workflow. This skill turns exhibition requirements into structured curatorial plans using the MetaCurator method, with rule-backed evidence, stable JSON-compatible outputs, clear v0.1/v0.2 boundaries, and no unsupported production claims.
---

# MetaCurator Curatorial Method

Use this skill to apply the MetaCurator exhibition planning method. The method turns a requirement brief into comparable curatorial strategies, then refines one selected plan into a detailed proposal and final report.

## Core Principle

Treat the exhibition plan as a decision pipeline, not a single writing task:

```text
Requirement input
→ A/B/C plan generation
→ Comparison and selection
→ Plan editing into edited_plan
→ Detailed proposal deepening
→ Final proposal report packaging
```

Keep outputs explainable. Major choices should cite a rule, case, technical reference, scoring reason, or stated assumption.

## Read Only What You Need

When working inside the MetaCurator repository, prefer these project references:

| Need | Read |
|---|---|
| Product flow and boundaries | `docs/00-product-brief.md`, `docs/01-v0.1-requirements.md`, `docs/10-v0.1-baseline.md` |
| JSON/data contracts | `docs/03-data-schema.md`, `schemas/plan-output.schema.json` |
| AI workflow | `docs/02-ai-workflow.md` |
| Rule and knowledge overview | `docs/05-rules-and-knowledge.md`, `docs/15-knowledge-rules-plan.md` |
| Curation rules | `rules/curation-rules.md` |
| Scoring | `rules/scoring-rubric.md`, `rules/evaluation-gates.md` |
| Type and media matching | `rules/type-matching-rules.md`, `rules/media-device-rules.md` |
| Spatial/layout reasoning | `rules/layout-arrangement-rules.md`, `rules/spatial-layout-rules.md`, `docs/knowledge/layout-generator-rules.md` |
| Accessibility and risk | `rules/accessibility-rules.md` |
| Cases and tech references | `knowledge/reference-cases.seed.json`, `knowledge/tech-references.seed.json` |
| RAG planning | `knowledge/rag/retrieval-strategy.md`, `knowledge/rag/chunking-policy.md`, `knowledge/rag/citation-policy.md` |

Do not bulk-load all references. Load the smallest set that supports the user request.

## Task Classification

Classify the request before producing or changing anything:

| Category | Use this skill for |
|---|---|
| v0.1 plan generation | Requirement parsing, A/B/C strategies, comparison, selected plan editing, detailed proposal, final report |
| knowledge rules / RAG planning | Rules, cases, evidence, scoring, retrieval policy, citation policy |
| docs/contracts | Explaining or updating method contracts |

Do not mix backend LLM implementation with space editor implementation in one pass. When the request is only about method, rules, cases, or planning, keep it in the knowledge/rules lane.

## Requirement Brief

Before generating plans, collect or infer these required fields:

```text
theme
exhibition_format
user_type
duration
people
total_area
budget
device
```

Optional but useful:

```text
project_goal
```

Never ask the user for system fields such as `id`, `uuid`, `sys_platform`, or `bstudio_create_time`.

If required fields are missing and the user expects a final plan, ask concise follow-up questions. If the user wants a draft anyway, state assumptions explicitly and mark them as assumptions.

## Workflow

### 1. Normalize Requirements

Convert free text into a clear requirement brief:

```text
Project context
Audience
Area and time constraints
Budget and device constraints
Project goal, if present
Known risks or unknowns
```

Check whether budget, area, duration, audience, and device conditions are coherent. Surface obvious conflicts early.

### 2. Build Research And Evidence Context

Use seed knowledge first:

- Select 1-3 relevant reference cases.
- Select rule references for narrative, audience, rhythm, type matching, media feasibility, accessibility, and spatial risk.
- Select technical references when media devices, projection, MR, sound, interaction, or maintenance are important.

Return evidence in user-facing language. Avoid exposing internal labels like "Orchestrator Agent" or "LLM Task" unless the user is asking about implementation.

### 3. Generate A/B/C Plans

Always make the three plans strategically different:

```text
A balanced: balances content, experience, and feasibility.
B cost-first: lowers complexity, cost, technical risk, and installation burden.
C immersive: strengthens projection, MR, interaction, atmosphere, and highlight spaces; accepts higher cost/risk.
```

Do not create three plans by changing only titles, slogans, or prose style.

Each plan should include:

```text
plan_id
strategy
title
positioning
concept
narrative_nodes
journey
exhibit_ideas
space_program
layout_strategy
cost_estimation
risk_notes
score and score_breakdown
pros
cons
evidence
```

Use controlled zone types:

```text
intro, timeline, archive, highlight, interactive, media, reflection, circulation, service
```

Use controlled content and delivery terms when possible. If the local schema still expects legacy `type`, map the concept back to the available controlled type table and explain the matching reason.

### 4. Compare And Recommend

Compare the original A/B/C draft plans. The comparison should not overwrite the drafts.

Use these dimensions:

```text
narrative
experience
spatial
cost
feasibility
audience fit
risk
```

Recommendation should explain:

- why the plan best fits the brief,
- what tradeoffs it accepts,
- what should be edited before deepening.

### 5. Edit The Selected Plan

When the user gives a direction such as "增强互动", "降低预算", or "突出校友情感", edit only the selected plan and create a lightweight change summary.

The edit output should include:

```text
source_plan_id
user_instruction
changed_sections
change_summary
score_before
score_after
dimension_score_delta
budget_delta
risk_delta
exhibit_count_delta
created_at
```

The edited result is `edited_plan`, also described as the preliminary plan final. It is not the same as the original draft plan. Preserve the original A/B/C plans for comparison.

### 6. Deepen Into Detailed Proposal

Deepening takes `edited_plan` and produces `detailed_proposal`.

Minimum content:

```text
source_plan_id
report_title / proposal_title
overview / concept_overview
hall_sections
exhibit_devices
visitor_journey
visual_style
image_prompts
effect_image_placeholders
implementation_notes
risk_notes
created_at
updated_at
```

Each hall section should define:

```text
id / section_id
title
role or purpose
narrative_goal / narrative_role
key_experience
atmosphere
linked exhibit devices
```

Each exhibit device should define:

```text
device_id
name
source_exhibit_id
type or delivery_medium
description
interaction_notes
image_prompt
effect_image_placeholder
implementation_notes
risk_notes
fallback or alternative
```

For v0.1-style work, do not claim real image generation. Use `image_prompt` plus placeholder path/text only.

### 7. Package The Final Report

The final report packages the detailed proposal. It should not invent a second plan.

Use a concise report structure:

```text
Project overview
Curatorial positioning
Narrative and visitor journey
Hall sections
Exhibit devices
Media and implementation notes
Budget and feasibility notes
Risks and fallbacks
Evidence / references
Next steps
```

## Quality Gates

Before finalizing, run these checks:

1. Required requirement fields are present or assumptions are explicit.
2. A/B/C plans differ in strategy, media mix, cost/risk, and spatial emphasis.
3. Narrative has 导入, 展开, 高潮, 回望 where appropriate.
4. Audience, language, and media fit the target visitor.
5. Exhibit types and zone types use controlled vocabularies where possible.
6. High-risk media have implementation notes and fallbacks.
7. Accessibility and safety risks are named without pretending to replace formal code review.
8. Major decisions carry rule/case/tech evidence or a clear rationale.
9. Original draft plans remain unchanged after editing.
10. Detailed proposal is generated from `edited_plan`, not directly from an unrelated new concept.

## Hard Boundaries

Do not do these unless the user explicitly asks for a separate implementation task and the repository branch/worktree permits it:

- Build a production backend.
- Build real RAG/vector search.
- Build a 2D drag editor or 3D preview.
- Claim real PDF export.
- Claim real image generation.
- Add account, login, collaboration, or persistence infrastructure.
- Let an LLM directly draw a floor plan.

For spatial planning, prefer:

```text
template + constraints + scoring + repair + human editing
```

## Output Style

For planning deliverables, write in Chinese unless the user requests another language. Keep field names and JSON keys in English when they need to align with schemas.

For implementation-facing outputs, include enough structure that the result can be converted to JSON. For user-facing proposals, hide internal schema details and use clear curatorial language.

## Useful Prompt Starters

Use these internally to stay aligned:

```text
Generate three strategy-distinct exhibition plans from this requirement brief.
Compare the original A/B/C plans and recommend one with tradeoffs.
Edit the selected plan according to this direction and produce a lightweight change summary.
Deepen edited_plan into a detailed proposal with hall sections and exhibit devices.
Package detailed_proposal into a final proposal report without creating new plan content.
Evaluate this plan against curation, type matching, accessibility, media risk, and evidence rules.
```
