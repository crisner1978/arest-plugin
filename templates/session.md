# AREST Modeling Session

## Meta
- **Date**: <date>
- **Bounded Context**: <context-name>
- **Seeded from code**: yes/no

## Entities Modeled
- <Entity1> — <brief description>
- <Entity2> — <brief description>

## Key Decisions
1. **<Decision>**: <What was decided and why>
2. **<Decision>**: <What was decided and why>

## Completeness Checklist

### Entity Completeness
- [ ] Every entity type has a reference scheme
- [ ] Every entity type has at least one relationship
- [ ] Value types vs entity types correctly distinguished
- [ ] Subtypes identified where applicable

### Relationship Completeness
- [ ] Every fact type has cardinality constraints on both roles
- [ ] Mandatory participation decided for every role
- [ ] N-ary relationships examined
- [ ] Inverse readings provided

### Constraint Completeness
- [ ] Uniqueness constraints on all unique roles
- [ ] Value constraints on enumerated types
- [ ] Ring constraints on self-relationships
- [ ] Subset/equality constraints where applicable
- [ ] Exclusion constraints where applicable

### Behavioral Completeness
- [ ] State machines for entities with lifecycles
- [ ] Every state machine has an initial state
- [ ] Every state machine has a terminal state
- [ ] Every cycle has an exit transition
- [ ] Derivation rules for computed values
- [ ] No dead-end non-terminal states

### Cross-Context Completeness
- [ ] External entity types identified
- [ ] Integration points documented

## Review Results
- **Verdict**: PASS / PASS WITH WARNINGS / BLOCKED
- **Blockers resolved**: <count>
- **Warnings acknowledged**: <count>
- **Notes**: <count>

## Open Questions
1. <Question deferred for later>

## Suggested Next Steps
- [ ] Model another bounded context → `/arest:model`
- [ ] Preview derived artifacts → `/arest:derive`
- [ ] Generate code → `/arest:generate`
- [ ] Stress-test further → `/arest:review`
