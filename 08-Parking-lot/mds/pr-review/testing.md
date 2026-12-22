# Testing

---

- Name the behavior and the smallest input that distinguishes correct from broken code. Check that the assertion would fail if the changed behavior were removed.
- Verify fixtures reach the intended branch. Check whether mocks replace the very behavior under review, such as transaction rollback or SQL constraints.
- Choose the narrowest faithful check. Use a unit test for pure calculations and the actual framework or database when its semantics decide the result.
- Look for order dependencies, shared state and sleeps. Prefer controlled clocks, explicit synchronization and bounded waits for observable results.
- Search adjacent suites before calling coverage missing. Describe the untested consequence separately from a proven implementation defect.

Example: a retry test verifies two calls but never checks the result. Make the first attempt fail and the second succeed. Assert the returned value and exactly one durable effect. Also check the final error when all attempts fail.