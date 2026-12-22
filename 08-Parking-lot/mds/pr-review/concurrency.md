# Concurrency

---

- Identify the shared object, its lifetime and the invariant that must hold. Confirm two callers can actually overlap, including across service instances.
- Split compound operations into reads and writes. Check which lock, atomic operation or transaction spans the whole decision. Thread-safe containers alone protect individual calls.
- Trace lock order and executor dependencies. For a blocked worker, identify what must run to release it and whether capacity remains.
- Follow cancellation, timeouts and exceptions through cleanup. Check whether timed-out work continues and races a retry.

Example: two workers both read one remaining slot before either decrements it. Use a barrier after the reads and assert exactly one reservation succeeds. Reject this finding if a conditional database update already enforces the limit and callers check its result.