---
name: arest:derive
description: Preview derived artifacts from FORML 2 readings without generating code. Shows what schema, API routes, state machines, and navigation hierarchy fall out of the current domain model. Use when user wants to see what their readings produce, preview the API shape, or validate the model's implications.
---

# AREST Derive — Preview Derived Artifacts

Read the `.domain/*.forml` files and derive the downstream artifacts, presenting them for review WITHOUT generating code files.

## Process

1. Read all `.forml` files from `.domain/`
2. For each bounded context, derive and display:

### Schema Preview
- Tables with columns, types, and constraints
- Foreign keys and join tables
- Indexes implied by query patterns

### API Routes Preview
- Resource hierarchy (parent/child/peer from UC analysis)
- Full route table with methods
- Nested routes for parent/child relationships

### State Machine Preview
- State diagram for each entity with a lifecycle
- Transition table (state x event → next state)
- Terminal states and reachability analysis

### Navigation Preview
- HATEOAS link structure per entity type
- Breadcrumb paths through the hierarchy
- Related collections

### Constraint Summary
- All constraints grouped by entity
- Each shown as: FORML 2 reading → compiled form → violation message

## Output

Display everything inline in the conversation. Do NOT write files — that's what `/arest:generate` is for. This is a preview/validation step.

If issues are found during derivation (e.g., ambiguous navigation hierarchy, conflicting constraints), flag them and suggest running `/arest:review`.

See [references/derived-artifacts.md](../references/derived-artifacts.md) for derivation rules.
