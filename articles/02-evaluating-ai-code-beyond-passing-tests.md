# Evaluating AI-Generated Code Beyond Passing Happy-Path Tests

When reviewing AI-generated pull requests, the most dangerous patches are not the ones that fail to compile. Broken imports and syntax errors are caught immediately. The real operational risk comes from **plausible, idiomatic implementations that pass standard happy-path tests while silently violating production invariants**.

While authoring 100 candidate implementations across 50 tasks in [CodeJudge-Lab](https://github.com/Shoaib-Bin-Rashid/codejudge-lab) (`v1.1.0`), automated calibration (`runner/calibration.py`) revealed that **48 of 50 (`96.0%`)** subtly flawed candidates still pass `>= 50%` of unit tests (up to `81.8%` on `cpp_15_monotonic_percentile_tracker`). Seven recurring failure patterns stood out across Python, C++17, and TypeScript. Here are five concrete examples showing why naive test suites miss them and what targeted evaluation tests must assert instead.

---

## 1. Content-Heuristic Deduplication vs. Idempotency Keys (`py_01`)

**The Plausible Mistake:** When asked to deduplicate retried expense-tracker sync events, models often hash `(amount_minor, updated_at_ms)` as a duplicate signature. It passes exact-retry tests and normal LWW update tests cleanly (`7/9` tests pass).

**The Hidden Failure:** Two legitimate back-to-back purchases of the same amount at the same millisecond — carrying distinct `id` and `idempotency_key` values — get silently dropped. That is silent financial data loss.

**Evaluation Check:** Explicitly test two records with identical `(amount_minor, updated_at_ms)` and distinct `idempotency_key`s, asserting `len(records) == 2` and `skipped_duplicates == 0`.

---

## 2. Lexicographic ISO-8601 Timestamp Comparison (`ts_01`)

**The Plausible Mistake:** Comparing ISO strings directly (`a.updatedAtIso > b.updatedAtIso`) works whenever every client emits normalized UTC `Z` strings. In our TypeScript sync benchmark, the flawed implementation passes `5/8` tests.

**The Hidden Failure:** Consider two timestamps representing the same day:
- `"2026-06-01T10:00:00+06:00"` = `04:00:00 UTC` (older)
- `"2026-06-01T05:00:00Z"` = `05:00:00 UTC` (newer)

Lexicographically, `'1' > '0'`, so the **older** Dhaka timestamp overwrites the **newer** UTC write.

**Evaluation Check:** Always pair mixed-offset ISO timestamps in sync tests and verify resolution against numeric `Date.parse()` epoch milliseconds, plus tombstone dominance when two differently formatted strings represent the exact same instant (`12:00:00+06:00 === 06:00:00Z`).

---

## 3. Unsigned Integer Underflow Near Zero (`cpp_06`)

**The Plausible Mistake:** A C++ sliding-window rate counter computes the expiration threshold as:
```cpp
uint64_t cutoff = ts_ms - window_ms + 1;
```
With typical synthetic test timestamps like `ts_ms = 5000, window_ms = 50`, every test passes.

**The Hidden Failure:** Right after system boot (or in deterministic unit tests starting at monotonic `t = 0`), `ts_ms = 10` with `window_ms = 1000` wraps `uint64_t` around to `~1.84 * 10^19`. Every recorded event satisfies `event < cutoff` and is immediately discarded — completely blinding the rate limiter.

**Evaluation Check:** Test `ts_ms < window_ms` (`t = 0, 5, 10` with `window_ms = 1000`) and enforce safe subtraction (`now_ms >= window_ms ? now_ms - window_ms + 1 : 0`, or compare `(now_ms - event) < window_ms` after checking `event <= now_ms`).

---

## 4. Prefix-Only Containment & Prototype Chain Escapes (`py_13`, `ts_04`, `cpp_05`)

Security bugs hide behind idiomatic one-liners:
- **Path Sandbox (`py_13`):** `os.path.normpath(...)` followed by `joined.startswith(root_real)` passes `../secret.txt`, yet fails against **sibling-prefix directories** (`/tmp/box_evil/flag.txt` starts with `/tmp/box`), **symlinks pointing outside root**, and **Windows backslash traversal (`..\\secret.txt`) on POSIX**.
- **Segment Routing (`cpp_05`):** `path.rfind(prefix, 0) == 0` lets `/admin-public` match `/admin` because it checks character prefixes rather than `/` segment boundaries.
- **Object Filter Lookup (`ts_04`):** Walking `cur = cur[segment]` without `Object.prototype.hasOwnProperty.call` and a blocklist for `__proto__`/`constructor`/`prototype` leaks inherited properties (`constructor.name === "Object"`, `toString`).

**Evaluation Check:** Every boundary validator should carry negative adversarial test cases for sibling prefixes, symlinks, mixed separators, and prototype keys.

---

## 5. Singleflight Promise Poisoning & Half-Open Thundering Herds (`ts_03`, `py_14`)

Concurrency bugs rarely surface when every mock returns `200 OK`:
- In `ts_03_async_request_coalescer`, clearing the in-flight map only inside `.then()` (forgetting `.finally()` or rejection cleanup) means a single transient `503` leaves a rejected `Promise` stuck in the map permanently, poisoning every subsequent retry for that key.
- In `py_14_circuit_breaker_fsm`, transitioning to `HALF_OPEN` without gating a single in-flight probe admits an unbounded wave of concurrent callers straight into a recovering dependency.

---

## A Practical Checklist for Code Evaluators

Before approving an AI-generated patch or finalizing an evaluation rubric, check five questions:
1. **What happens at boundary zero or wrap-around?** (unsigned underflow, `t = 0`, empty collections, exact expiry `now == exp`)
2. **Does it compare canonical values or raw encodings?** (`Date.parse()` vs ISO strings, `Path.resolve().relative_to()` vs `startswith()`, integer minor units vs IEEE-754 floats)
3. **What happens on failure paths and retries?** (rejected promises, partial multi-hunk rollback, non-idempotent retries)
4. **Can caller inputs or shared state be mutated?** (shallow copies leaking nested lists/dicts)
5. **Are deny/security rules order-independent and fail-closed?** (explicit-deny dominance, tenant isolation before role short-circuits)

Every example above is executable and reproducible in [CodeJudge-Lab](https://github.com/Shoaib-Bin-Rashid/codejudge-lab).
