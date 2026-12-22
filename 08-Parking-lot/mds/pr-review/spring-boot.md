# Spring Boot

---

- Resolve the active profile, property precedence and bean conditions. Compare defaults with deployed overrides before predicting startup failure.
- Follow calls through the actual Spring proxy. Check transaction propagation, rollback rules, caught exceptions and work dispatched to other threads.
- Compare request binding, validation, response fields and exception mapping with existing clients. Distinguish a missing value from an explicit null.
- Confirm lazy database access happens while the required persistence context is open. Check whether a transactional test hides a production boundary.

Example: a method now calls its own `REQUIRES_NEW` method directly. In proxy mode the inner write can roll back with the outer transaction. Verify the required independent commit by forcing an outer rollback and reading from a fresh transaction. Check for aspect weaving before reporting.