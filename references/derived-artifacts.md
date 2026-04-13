# Derived Artifacts Reference

How FORML 2 readings compile to downstream artifacts. All derivations follow the AREST paper's theorems.

## Schema Derivation

### Entity Type → Table
Each entity type becomes a table. The reference scheme becomes the primary key.

```forml
Order (.OrderId) is an entity type.
```
→ `orders` table with `order_id` as PK

### Binary Fact Type → Column or Join Table

**Functional (UC on one role)**: Column on the many-side table.
```forml
Each Order was placed by exactly one Customer.
```
→ `orders.customer_id` FK to `customers`

**Non-functional (no UC)**: Join table.
```forml
Customer has Interest.
-- (no uniqueness constraint → many-to-many)
```
→ `customer_interests` join table

### Unary Fact Type → Boolean Column
```forml
Order is expedited.
```
→ `orders.is_expedited` BOOLEAN

### Constraints → DDL

| FORML 2 | SQL |
|---|---|
| `exactly one` | `NOT NULL` + `UNIQUE` on FK |
| `at most one` | `UNIQUE` on FK |
| `some` (mandatory) | `NOT NULL` |
| Value constraint | `CHECK (col IN (...))` |
| Spanning UC | `UNIQUE (col1, col2)` |
| Subset constraint | `FOREIGN KEY` or trigger |
| Exclusion constraint | `CHECK` or trigger |

### State Machine → Status Column + Transition Table
```
orders.status VARCHAR NOT NULL DEFAULT 'Draft'
order_transitions (order_id, event, from_status, to_status, timestamp)
```

## API Route Derivation (Theorem 4b)

### Navigation Hierarchy from UC Analysis

For each binary fact type, examine the uniqueness constraint:

1. **UC on role of entity A** (A is functionally dependent on B):
   - A is a **child** of B
   - Route: `GET /b/:id/a` (collection of A under B)
   - Route: `GET /a/:id` (direct access)

2. **Spanning UC** (both roles):
   - **Peer** resources at the same hierarchy level
   - Route: Both at root level

3. **No UC** (many-to-many):
   - **Related collection** on both sides
   - Route: `GET /a/:id/b` and `GET /b/:id/a`

### Standard CRUD per Entity Type

```
GET    /<entities>          → list (with filtering)
POST   /<entities>          → create
GET    /<entities>/:id      → read
PUT    /<entities>/:id      → update
DELETE /<entities>/:id      → delete (transition to terminal state)
```

### State Machine Transitions

```
POST   /<entities>/:id/transitions   → apply event
GET    /<entities>/:id/transitions   → available transitions (Theorem 4a)
```

### Nested Routes (Parent/Child)

```
GET    /customers/:id/orders         → orders for customer
POST   /customers/:id/orders         → create order for customer
```

## HATEOAS Link Derivation (Theorem 4)

### Transition Links (4a)
Available transitions based on current state:

```json
{
  "status": "Draft",
  "_links": {
    "submit": { "href": "/orders/123/transitions", "method": "POST" },
    "cancel": { "href": "/orders/123/transitions", "method": "POST" }
  }
}
```

Only transitions whose `from` status matches the current status appear.

### Navigation Links (4b)
Parent, child, and peer links based on UC analysis:

```json
{
  "_links": {
    "customer": { "href": "/customers/456" },
    "line-items": { "href": "/orders/123/line-items" },
    "self": { "href": "/orders/123" }
  }
}
```

## State Machine Derivation

From transition declarations, derive:
- State diagram (nodes = statuses, edges = transitions)
- Transition guard table (which events are valid in which states)
- Terminal states (no outgoing transitions)
- Reachability analysis (can every state be reached from initial?)

## Constraint Violation Messages (Corollary 2)

Every constraint violation is reported as the original FORML 2 reading:

```
Violation: Each Order was placed by exactly one Customer.
Entity: Order (ord-123)
Details: Order has 0 Customers in role 'placed by' (expected exactly 1)
```

The error message IS the specification. No separate error message authoring.
