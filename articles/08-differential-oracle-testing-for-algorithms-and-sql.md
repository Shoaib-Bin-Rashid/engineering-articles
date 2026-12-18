# Differential Oracle Testing for Algorithms and SQL Query Plans

Hand-written unit tests are great at verifying known requirements, but surprisingly bad at discovering edge cases you forgot to imagine. Two complementary techniques close that blind spot across algorithmic code and database queries: **randomized differential oracle testing** and **query-plan assertion testing**.

Both are implemented and verified in CI across [Engineering Design & Debugging Lab v1.1.0](https://github.com/Shoaib-Bin-Rashid/engineering-design-and-debugging-lab) (`60/60` pytest passing) and [SQL-Systems-Eval-Lab v1.0.0](https://github.com/Shoaib-Bin-Rashid/sql-systems-eval-lab) (`31/31` pytest passing across `15` SQL tasks).

---

## 1. Differential Fuzzing: Optimal Algorithm vs. Brute-Force Oracle

When implementing an `O(n)` or `O(n log n)` algorithm (Kadane's, monotonic histogram stack, Dijkstra, patience-sorting LIS, Floyd's cycle entry, divide-and-conquer inversion counting, or bitmask N-Queens), the failure modes live in subtle boundary transitions:
- All-negative arrays in Kadane's (`best = nums[0]`, never `0`).
- Negative numbers and repeated zeros in `subarray_sum_equals_k` (where sliding windows fail silently).
- Equal-timestamp tie-breaking in sweep-line interval scheduling (departures `-1` must sort before arrivals `+1` for half-open `[start, end)` intervals).
- Duplicate values in merge-sort inversion counting (`arr[i] <= arr[j]` preserves stability; `<` overcounts ties!).

Instead of relying on 4 hardcoded examples, [`src/debuglabs/dsa_oracle.py`](https://github.com/Shoaib-Bin-Rashid/engineering-design-and-debugging-lab/blob/main/src/debuglabs/dsa_oracle.py) pairs every single one of the **14 core CS topics** with a trivially simple brute-force reference oracle (e.g., `O(n^2)` nested loops, Bellman-Ford for Dijkstra, root-to-node path intersection for binary tree LCA, `itertools.permutations` for N-Queens).

[`tests/test_dsa_oracle.py`](https://github.com/Shoaib-Bin-Rashid/engineering-design-and-debugging-lab/blob/main/tests/test_dsa_oracle.py) then runs deterministic seeded randomized differential trials (`40–60` random instances per topic plus boundary cases) asserting exact equality between optimal and oracle implementations — executing all 14 differential suites in **`< 0.6s`** with zero external dependencies.

---

## 2. Beyond Row Equality in SQL: Testing `EXPLAIN QUERY PLAN` & Isolation

Database evaluation has the same blind spot as unit testing: **two SQL queries can return identical rows on a 10-row test table while one performs a catastrophic full table scan (`SCAN events`) or leaks cross-tenant data under a `NULL` or injection edge case.**

In [`sql-systems-eval-lab`](https://github.com/Shoaib-Bin-Rashid/sql-systems-eval-lab) (`15` tasks, `49` assertions, `15/15` subtle SQL defects caught), tests assert three invariants that naive row checks miss:
1. **Three-Valued `NULL` Traps (`sql_03`):** `WHERE id NOT IN (SELECT user_id FROM blocked)` silently returns **0 rows** if `blocked.user_id` contains a single `NULL`. Replacing it with `NOT EXISTS` eliminates the three-valued logic trap.
2. **Physical Access Path Assertions (`sql_08`):** After executing `CREATE INDEX idx_events_tenant_ts ON events(tenant_id, created_at)`, the harness runs `EXPLAIN QUERY PLAN` and asserts `"SEARCH events USING"` with `"idx_events_tenant_ts"` (accepting both `USING INDEX` and `USING COVERING INDEX` while rejecting `SCAN events`).
3. **ACID Atomic Transfers & Multi-Tenant SQLi Guards (`sql_09`, `sql_15`):** Tests verify rollback on overdraft (`CHECK (balance >= 0)` + `BEGIN IMMEDIATE`), unique idempotency keys, and parameterized bindings rejecting `' OR '1'='1` tenant-escape payloads.

---

## Key Principle

Whenever correctness depends on non-obvious invariants — asymptotic optimality, index usage, ACID atomicity, or boundary tie-breaking — **make the invariant directly executable in CI** using a brute-force oracle, a query-plan assertion, or a discriminative failure fixture.
