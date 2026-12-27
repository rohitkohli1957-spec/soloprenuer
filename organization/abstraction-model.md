# Abstraction Model

The six logical levels are:

| Level | Meaning |
|---|---|
| L0 | Organization: vision, governance, resources, businesses, shared knowledge |
| L1 | Department: persistent capability with mandate and accountability |
| L2 | Agent Team: collaborative unit assembled around an objective |
| L3 | Agent: provider-independent professional role |
| L4 | Skill: reusable knowledge, method, or competency |
| L5 | Tool: executable capability or integration |

These are logical abstractions, not a mandatory runtime hierarchy. Organizations are recursively composable: an organization can own departments and consume capabilities from a parent. Teams can be hierarchical, sequential, parallel, or network-based; agents and skills may be reused across departments. Agent definitions remain distinct from future runtime instances.

## Definition relationships
- L0 organizations may own child organizations recursively and own departments or consume approved shared capabilities.
- L1 departments own persistent mandates and professional accountability; they expose capabilities through approved service contracts.
- L2 teams reference professional roles and objectives; membership may span departments and is not a transfer of ownership or access.
- L3 agents define role, responsibilities, authority boundaries, required skills and permitted tools. Qualified human professionals may fulfill applicable roles without being treated as AI runtime instances.
- L4 skills describe reusable methods, knowledge and competencies; multiple agents may reference the same skill.
- L5 tools execute bounded capabilities or integrations; use requires explicit authorization and appropriate input/output contracts.

## Separate concerns
Objectives (O0–O3), decision categories (D1–D4), assurance levels (Q1–Q4), governance precedence and runtime execution graphs are separate dimensions, not additional abstraction levels. Founder direct execution (GOV-03) may bypass discretionary routing without altering definitions or mandatory controls.

## Runtime boundary
Canonical definitions use stable IDs and references. Runtime instances bind an approved assignment, context, identity, resources and execution state to definitions. Context selection, orchestration, persistence, scheduling and enforcement are separate implementation concerns. No specific framework, model, database or infrastructure is mandated. Reuse does not imply unrestricted access or duplicated canonical definitions.
