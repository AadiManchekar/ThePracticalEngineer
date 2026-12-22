# Performance

---

- Pick a work unit such as one page, request or event. Compare before and after counts for remote calls, queries, allocations and bytes retained.
- Establish realistic limits from pagination, batch sizes, pool capacity and retention settings. Include retries and nested fan-out. Distinguish peak memory from total allocations.
- Check whether batching, caching or lazy execution changes the apparent cost. Compare equivalent workloads and report measurements separately from estimates.
- For queues, compare arrival and completion rates and identify what happens at capacity. A larger buffer can delay overload without increasing throughput.

Example: replacing one batch lookup with one uncached synchronous lookup per row turns a 100-row page into 100 calls. Verify with a call counter on distinct IDs. Do not claim a specific latency increase without timing evidence.