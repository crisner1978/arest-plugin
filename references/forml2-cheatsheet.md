# FORML 2 Cheat Sheet

Quick reference for the most common patterns. See `forml2-syntax.md` for the full grammar.

## Entity Types

```forml
-- Simple entity with reference scheme (canonical form)
Order is an entity type.
  Reference Mode: .OrderId
Customer is an entity type.
  Reference Mode: .Name
Product is an entity type.
  Reference Mode: .SKU

-- Entity with compound reference
LineItem is an entity type.
  Reference Mode: .Order + .Product

-- Value type (no independent identity)
Money is a value type.
EmailAddress is a value type.

-- Shorthand (acceptable during modeling, expand in final output):
-- Order (.OrderId) is an entity type.
```

## Fact Types (Relationships)

```forml
-- Binary fact type with both readings
Order was placed by Customer / Customer placed Order.

-- Unary fact type (boolean property)
Order is expedited.

-- Ternary fact type
Customer rated Product with Rating.
```

## Cardinality Constraints

```forml
-- Exactly one (mandatory + unique)
Each Order was placed by exactly one Customer.

-- At most one (unique, not mandatory)
Each Customer has at most one PrimaryAddress.

-- At least one (mandatory, not unique)  
Each Customer placed some Order.

-- Bounded
Each Team has at least 2 and at most 10 Member(s).
```

## Mandatory Constraints

```forml
-- Alethic (default — system enforced, no prefix needed)
Each Order was placed by some Customer.

-- Deontic (policy — produces warning, allows override)
It is obligatory that each Customer has some EmailAddress.
```

## Value Constraints

```forml
-- Enumerated values
The possible values of Order.Priority are {'Low', 'Medium', 'High', 'Critical'}.
The possible values of Order.Status are {'Draft', 'Placed', 'Shipped', 'Delivered', 'Cancelled'}.
```

## Uniqueness Constraints

```forml
-- Single-role uniqueness (already implied by "exactly one" / "at most one")
Each Order was placed by at most one Customer.

-- Spanning uniqueness (compound key)
For each Order and Product, at most one LineItem exists.

-- External uniqueness
Each combination of FirstName and LastName identifies at most one Customer.
```

## Subset / Equality Constraints

```forml
-- Subset: if X then must Y
If some Customer placed some Order then that Customer has some Account.

-- Equality: if and only if
Customer placed Order if and only if Customer has Account that manages Order.
```

## Exclusion Constraints

```forml
-- Mutual exclusion (binary form)
No Person is a Customer and is an Employee.

-- Mutual exclusion (n-ary / group form)
At most one of the following holds:
  Person is a Customer;
  Person is an Employee;
  Person is a Vendor.

-- Exclusive or (exactly one must hold)
Exactly one of the following holds: Order is domestic, Order is international.
```

## Ring Constraints

```forml
-- Irreflexive (can't relate to self)
No Person manages the same Person.

-- Asymmetric (if A→B then not B→A)
If Person1 manages Person2 then it is impossible that Person2 manages Person1.

-- Acyclic (no cycles allowed)
No Person may cycle back to the same Person via one or more traversals through manages.

-- Intransitive
If Person1 manages Person2 and Person2 manages Person3 
  then it is impossible that Person1 manages Person3.
```

## State Machines (AREST Extension)

> **Note:** State machine syntax is an AREST extension to FORML 2, not part of the
> canonical NORMA verbalization. It compiles to XState-compatible state machine
> definitions. See: stately.ai, state.do

```forml
-- Define states and transitions
Status 'Draft' is initial in State Machine Definition 'Order'.

Transition 'submit' is from Status 'Draft'.
Transition 'submit' is to Status 'Submitted'.

Transition 'approve' is from Status 'Submitted'.
Transition 'approve' is to Status 'Approved'.

Transition 'cancel' is from Status 'Draft'.
Transition 'cancel' is to Status 'Cancelled'.

Transition 'cancel' is from Status 'Submitted'.
Transition 'cancel' is to Status 'Cancelled'.

-- 'Cancelled' has no outgoing transitions → terminal state
```

## Derivation Rules

```forml
-- Computed value
LineItem.Subtotal is derived as LineItem.Quantity * LineItem.UnitPrice.

-- Aggregation
Order.Total is derived as sum of LineItem.Subtotal where LineItem belongs to Order.
Order.ItemCount is derived as count of LineItem where LineItem belongs to Order.

-- Conditional derivation
Order.IsLarge is derived as Order.Total > 1000.

-- Chained derivation  
Customer.TotalSpend is derived as sum of Order.Total where Customer placed Order.
```

## Comments

```forml
-- This is a comment
-- Comments explain non-obvious modeling decisions
```

## Key Principles

1. **Every reading should make sense as an error message.** "Each Order was placed by exactly one Customer" → violation message: "Each Order was placed by exactly one Customer"
2. **Fact types are elementary.** Each captures one atomic piece of information.
3. **If it has a lifecycle, it has a state machine.** Don't use a status enum without transitions.
4. **Alethic = physics of the system** (cannot be violated). **Deontic = policy** (can be overridden with warning).
5. **Reference schemes are identity.** How you identify an entity determines how you query, link, and merge it.
