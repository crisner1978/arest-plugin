---
name: arest:audit
description: Reverse-engineer the implicit domain model from existing code (schemas, validation, state machines, API routes) and compare against .domain/ FORML 2 readings. Produces a drift/gap report. Use when user wants to check if code matches domain model, find inconsistencies, or assess re-architecture scope.
---

# AREST Audit — Find the Informal Layer

Examine existing code to find where domain knowledge is encoded, extract the implicit model, and compare it against the formal `.domain/` readings (if they exist).

## Phase 1: Discovery

Scan the codebase for domain knowledge encoded in:

1. **Database schemas** — migrations, Prisma/Drizzle schemas, SQL files, ORM model definitions
2. **Validation logic** — Zod schemas, Joi, express-validator, custom validation functions
3. **State machines** — XState definitions, status enums, transition logic, workflow code
4. **API routes** — Express/Hono/Next.js routes, OpenAPI specs, GraphQL schemas
5. **Type definitions** — TypeScript interfaces, type unions, enums
6. **Business rules** — if/else chains, guard clauses, authorization checks

For each discovery, note: file path, what domain fact it encodes, and whether it's the same fact encoded differently elsewhere.

## Phase 2: Extraction

Express the discovered domain knowledge as FORML 2 readings. This is the "implicit model" — what the code says the domain IS, whether or not anyone documented it.

Use shorthand during extraction, formalize at the end.

## Phase 3: Comparison

If `.domain/*.forml` files exist, compare:

### Drift Report
Facts that exist in both but disagree:
- Code says X, readings say Y
- Constraint in code but not in readings (or vice versa)
- State machine transitions that differ

### Gap Report — Code Has, Readings Don't
Domain knowledge encoded in code that isn't captured in FORML 2 readings.

### Gap Report — Readings Have, Code Doesn't  
FORML 2 readings that aren't implemented in code.

### Redundancy Report
The same domain fact encoded in multiple places in the code (the informal layer at its worst).

## Phase 4: Output

Write `.domain/AUDIT.md` with:
- Discovery inventory (where domain knowledge lives in code)
- Extracted implicit model (FORML 2 readings)
- Drift/gap/redundancy reports
- Prioritized recommendations

If no `.domain/` exists yet, suggest running `/arest:model` seeded from the audit findings.

## Spawn Strategy

Use parallel sub-agents for large codebases:
- Agent 1: Scan schemas and migrations
- Agent 2: Scan validation and business rules
- Agent 3: Scan API routes and type definitions
- Agent 4: Scan state machines and workflow logic

Merge findings before extraction.
