# Domain Overrides

Platform-specific concerns that don't belong in FORML 2 readings.
These are intentional deviations from what the domain model would generate by default.

## Format

Each override should specify:
- **What**: The entity/relationship/constraint affected
- **Override**: What changes from the default derivation
- **Why**: The platform concern driving the override (performance, compatibility, external requirement)

## Example

```markdown
## Order.Total Index
- **What**: Order.Total derived attribute
- **Override**: Add database index on orders.total
- **Why**: Frequently filtered/sorted in API queries, derivation is too slow to compute on read
```

---

<!-- Add overrides below -->
