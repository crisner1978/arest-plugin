# FORML 2 Full Syntax Reference

Complete reference for all FORML 2 constructs supported by AREST domain modeling.

## 1. Type Declarations

### Entity Types
An entity type has independent identity via a reference scheme.

```forml
<Name> is an entity type.
  Reference Mode: .<RefAttribute>

<Name> is an entity type.
  Reference Mode: .<Attr1> + .<Attr2>              -- compound reference
```

The reference scheme (on a separate indented line) defines how instances are identified. This becomes the primary key.

**Shorthand:** `<Name> (.<RefAttribute>) is an entity type.` is acceptable during modeling interviews but should be expanded to canonical form in final output.

### Value Types
A value type has no independent identity. It exists only as a property of an entity.

```forml
<Name> is a value type.
```

Value types map to columns, not tables. They don't have their own endpoints.

### Subtypes
```forml
<Subtype> is a subtype of <Supertype>.
```

Subtypes inherit all fact types and constraints of their supertype. Subtype discrimination can be:
- **Exclusive**: exactly one subtype per instance
- **Exhaustive**: every instance belongs to some subtype
- Both, neither, or any combination

```forml
-- Exclusive and exhaustive partition
Each Person is exactly one of Customer, Employee, Vendor.

-- Non-exclusive (can be both)
Person is a Customer.
Person is an Employee.
-- (no exclusion constraint → can be both)
```

## 2. Fact Types

### Binary Fact Types
The most common form. Two entity/value types related by a predicate.

```forml
<Noun1> <predicate> <Noun2>.
<Noun1> <predicate> <Noun2> / <Noun2> <inverse-predicate> <Noun1>.
```

The forward and inverse readings are separated by `/`. Both are valid ways to read the same fact.

Examples:
```forml
Order was placed by Customer / Customer placed Order.
Employee works for Department / Department employs Employee.
Product has Price / Price is of Product.
```

### Unary Fact Types
Boolean properties of an entity.

```forml
<Noun> is <adjective>.
<Noun> <verb>.
```

Examples:
```forml
Order is expedited.
Customer is verified.
Product is discontinued.
```

### Ternary and N-ary Fact Types
Three or more nouns in a single fact.

```forml
<Noun1> <pred1> <Noun2> <pred2> <Noun3>.
```

Examples:
```forml
Customer rated Product with Rating.
Employee worked on Project during Period.
```

Use sparingly. Often a ternary hides an associative entity:
```forml
-- Instead of: Customer rated Product with Rating
-- Consider:
Review is an entity type.
  Reference Mode: .Customer + .Product
Review was written by Customer.
Review is about Product.
Review has Rating.
```

### Objectified Fact Types (Nesting)
A fact type that is itself treated as an entity.

```forml
[Order was placed by Customer] is called Placement.
Placement occurred on Date.
```

## 3. Constraints

### 3.1 Cardinality Family

These constrain how many times a role can be played.

| Pattern | Constraint | Meaning |
|---|---|---|
| `Each X <pred> exactly one Y` | UC + MC | Unique and mandatory |
| `Each X <pred> at most one Y` | UC | Unique, not mandatory |
| `Each X <pred> some Y` | MC | Mandatory, not unique |
| `Each X <pred> at least k and at most m Y` | FC | Frequency bound |
| `Each X <pred> more than one Y` | — | Minimum 2 |
| `No X <pred> more than one Y` | UC | Same as "at most one" |

**UC** = Uniqueness Constraint (at most one)
**MC** = Mandatory Constraint (at least one)
**FC** = Frequency Constraint (bounded range)

### 3.2 Membership Family

These constrain which tuples may or must exist.

#### Subset Constraint (SS)
If a tuple exists in one fact type, a corresponding tuple must exist in another.

```forml
If some <Noun1> <pred1> some <Noun2> then that <Noun1> <pred2> that <Noun2>.
If some <Noun1> <pred1> some <Noun2> then that <Noun1> <pred2> some <Noun3>.
```

#### Equality Constraint (EQ)
Bidirectional subset — two fact types have the same population.

```forml
<Noun1> <pred1> <Noun2> if and only if <Noun1> <pred2> <Noun2>.
```

#### Exclusion Constraint (XC)
Tuples in one fact type must not appear in another.

```forml
-- Binary form (preferred)
No <Noun1> <pred1> some <Noun2> and <pred2> that <Noun2>.

-- N-ary / group form
At most one of the following holds:
  <Noun> <pred1> <Noun2>;
  <Noun> <pred2> <Noun3>.
```

#### Exclusive Or (XO)
Exactly one of several facts must hold.

```forml
Exactly one of the following holds:
  <Noun> <pred1> <Noun2>;
  <Noun> <pred2> <Noun3>.
```

#### Inclusive Or (OR)
At least one of several facts must hold.

```forml
At least one of the following holds:
  <Noun> <pred1>;
  <Noun> <pred2>.
```

### 3.3 Ring Constraints

Constraints on recursive relationships (where an entity relates to itself).

| Kind | Code | Pattern |
|---|---|---|
| Irreflexive | IR | `No X <pred> the same X.` |
| Asymmetric | AS | `If X1 <pred> X2 then it is impossible that X2 <pred> X1.` |
| Symmetric | SY | `If X1 <pred> X2 then X2 <pred> X1.` |
| Antisymmetric | AT | `If X1 <pred> X2 and X2 <pred> X1 then X1 is that X2.` |
| Intransitive | IT | `If X1 <pred> X2 and X2 <pred> X3 then it is impossible that X1 <pred> X3.` |
| Transitive | TR | `If X1 <pred> X2 and X2 <pred> X3 then X1 <pred> X3.` |
| Acyclic | AC | `No X may cycle back to the same X via one or more traversals through <pred>.` |

### 3.4 Value Constraints (VC)

Restrict the values a role can take.

```forml
The possible values of <Noun>.<Attribute> are {<value1>, <value2>, ...}.
The possible value of <Noun>.<Attribute> is <value>.    -- single value
```

### 3.5 Modality

Every constraint has a modality:

- **Alethic** (default): System-enforced. Cannot be violated. Transaction rejected on violation.
- **Deontic**: Policy-enforced. Produces a warning but allows the operation.

```forml
-- Alethic (default — no prefix needed)
Each Order was placed by exactly one Customer.

-- Deontic (prefix with modality)
It is obligatory that each Customer has some EmailAddress.
It is forbidden that some Order has Total greater than 100000.
It is permitted that some Customer has no PhoneNumber.
```

## 4. State Machines (AREST Extension)

> **Note:** State machine syntax is an AREST extension to FORML 2, not part of the
> canonical NORMA verbalization. NORMA supports dynamic rules and state annotations
> on fact types, but not explicit state machine declarations. This syntax is from
> the AREST paper (Lippert, Drivly Inc) and compiles to XState-compatible definitions.
> See: stately.ai, state.do

### Declaration

```forml
Status '<name>' is initial in State Machine Definition '<EntityType>'.

Transition '<event>' is from Status '<source>'.
Transition '<event>' is to Status '<target>'.
```

### Rules

- Exactly one initial state per state machine
- A state with no outgoing transitions is terminal
- Every cycle must have an exit transition (liveness)
- Deletion is modeled as a transition to a terminal state, not a separate operation
- The current state determines which transitions (and thus which API actions) are available

### Subtype States

States can form a subtype hierarchy:

```forml
Status 'Active' is a supertype of Status 'InProgress', Status 'OnHold'.
```

Subtypes inherit the transitions of their supertypes.

## 5. Derivation Rules

### Simple Computation
```forml
<Entity>.<Derived> is derived as <expression>.
```

### Aggregation
```forml
<Entity>.<Derived> is derived as <agg> of <Source>.<Attr> where <join-condition>.
```

Aggregation functions: `sum`, `count`, `min`, `max`, `avg`

### Conditional
```forml
<Entity>.<Derived> is derived as <expr1> if <condition>, otherwise <expr2>.
```

### Chained
Derivation rules can reference other derived values. The engine evaluates to a fixed point (all derivations resolve). Circular derivations are rejected at compile time.

## 6. Comments and Annotations

```forml
-- This is a comment (not compiled, for documentation only)

-- @context: ordering
-- @owner: payments-team  
-- @since: 2024-01-15
```

Annotations (comments starting with `@`) are preserved in metadata but don't affect the model.

## 7. Grammar Structure

Every FORML 2 sentence falls into one of three structural families, determined by its prefix:

1. **Quantified constraints**: Start with `Each`, `For each`, `No`, `It is obligatory/forbidden/permitted/impossible/possible that`
2. **Conditional constraints**: Start with `If`
3. **Multi-clause constraints**: Start with `Exactly one of`, `At least one of`, `At most one of`, or contain `if and only if`

Within each family, the parse is deterministic. Entity/value type names are resolved by longest-first matching. No declared name may contain a grammar keyword as a substring (enforced by the compiler).
