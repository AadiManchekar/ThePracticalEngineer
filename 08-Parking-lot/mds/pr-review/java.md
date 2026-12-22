# Java

---

- Check the configured Java release before judging API availability. Compare public signatures with callers, including overload selection and null handling.
- Follow collection ownership. Check whether callers mutate returned values, rely on iteration order or change fields used by `equals` and `hashCode` after insertion.
- Trace who closes resources on early returns and exceptions. A lazy stream cannot consume a reader already closed by the returning method.
- Check whether exception translation preserves causes and whether interrupted work propagates interruption or restores the flag when appropriate.

Example: replacing a mutable list with `Stream.toList()` breaks a caller that sorts it in place. Locate that caller and verify the sort runs before reporting. Read-only consumers do not establish a regression.