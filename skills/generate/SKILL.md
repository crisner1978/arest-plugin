---
name: arest:generate
description: Compile FORML 2 readings into actual code — database schemas, API routes, state machine implementations, validation logic, TypeScript types, and UI scaffolding. Reads .domain/*.forml files and generates code matching the project's tech stack. Use when user is ready to turn their domain model into working code.
---

# AREST Generate — Compile Facts to Code

Read `.domain/*.forml` files and generate code artifacts that faithfully implement the domain model.

## Phase 0: Stack Detection

Before generating, detect the project's tech stack:

1. **Database**: Drizzle, Prisma, Knex, raw SQL, or other
2. **API framework**: Hono, Express, Next.js, Fastify, or other
3. **Validation**: Zod, Joi, Valibot, or other
4. **State machine**: XState, custom, or none
5. **Types**: TypeScript, JSDoc, or plain JS
6. **UI framework**: React, Vue, Svelte, or none

If no clear stack, ask the user. Generate for the detected/chosen stack.

Respect `.domain/overrides.md` for platform-specific deviations.

## Phase 1: Schema Generation

From entity types and fact types, generate:
- Table definitions with columns, types, PKs, FKs
- Constraints (CHECK, UNIQUE, NOT NULL) from FORML 2 constraints
- Join tables for non-functional relationships
- Migration files if the project uses migrations

## Phase 2: Type Generation

From entity types and fact types, generate:
- TypeScript interfaces for each entity
- Enum types from value constraints
- Input/output types for create/update operations
- Relationship types

## Phase 3: Validation Generation

From constraints, generate:
- Validation schemas (Zod/Joi/etc.) matching FORML 2 constraints
- Error messages that ARE the original readings (Corollary 2)
- Alethic constraints → hard validation (reject)
- Deontic constraints → soft validation (warn)

## Phase 4: State Machine Generation

From state machine declarations, generate:
- State enum
- Transition table/map
- Guard functions
- Available transitions function (current state → valid events)
- Transition execution function

## Phase 5: API Route Generation

From navigation hierarchy (Theorem 4b), generate:
- CRUD routes for each entity type
- Nested routes for parent/child relationships
- Transition endpoint for state machine entities
- HATEOAS link generation in responses
- List endpoints with filtering by related entities

## Phase 6: UI Scaffolding (if applicable)

From fact types and constraints, generate:
- Form components with correct field types
- Validation messages from readings
- State-driven action buttons (available transitions)
- Navigation structure (sidebar, breadcrumbs) from hierarchy
- List/detail views per entity type

## Output

- Write generated files to appropriate locations in the project
- Mark all generated files with a header comment: `// Generated from .domain/<context>.forml — do not edit directly`
- Update `.domain/derived/` with a manifest of what was generated and where
- Suggest running tests or starting dev server to verify

## Spawn Strategy

Use parallel sub-agents for independent generation:
- Agent 1: Schema + migrations
- Agent 2: Types + validation
- Agent 3: API routes
- Agent 4: UI scaffolding (if applicable)

Each agent reads the same `.forml` files independently.
