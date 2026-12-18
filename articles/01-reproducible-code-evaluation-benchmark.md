# How I Built a Reproducible Multi-Language Code Evaluation Benchmark

When evaluating AI-generated code — or reviewing a candidate's pull request — running a few happy-path assertions rarely tells you whether the implementation is production-safe. Most modern coding models write clean, idiomatic syntax that passes obvious unit tests while still failing on timezone-offset comparisons, integer overflow, symlink escapes, or concurrent half-open probes.

To study and demonstrate rigorous software evaluation engineering, I built **[CodeJudge-Lab](https://github.com/Shoaib-Bin-Rashid/codejudge-lab)**: an open-source, reproducible benchmark of **50 original engineering tasks** across **Python (22)**, **C++17 (15)**, and **TypeScript (13)**, totaling **412 automated tests** (+20 harness & calibration meta-tests) and **150 verified implementation runs**.

---

## 1. The Core Design Principle: Three-Way Discriminative Validity

A common failure mode in custom coding benchmarks is **weak or overfitted test suites**:
- If tests are too weak, buggy implementations slip through with 100% pass rates.
- If tests are overfitted to private helper names or a single data structure, valid alternative solutions fail unfairly.

CodeJudge-Lab enforces a strict **three-way verification invariant** on every single task before it can enter the repository:

1. **`reference` implementation MUST PASS 100%** — proves the specification is unambiguous and satisfiable.
2. **`valid_alt` implementation MUST PASS 100%** — uses a genuinely different algorithm or data structure (for example, coordinate-compression sweep line vs. interval sorting in `py_03_interval_merger_acl`, or `std::deque` vs. modular circular array in `cpp_01_ring_buffer`), proving tests validate *observable contract behavior*.
3. **`flawed_subtle` implementation MUST FAIL >= 1 targeted edge-case test** — while still passing 35–75% of baseline happy-path tests, proving the suite has genuine discriminative power against realistic LLM mistakes.

If any of the 150 runs (`50 tasks x 3 variants`) violates its expected outcome, the evaluator exits non-zero and fails CI.

---

## 2. Architecture of the Multi-Language Runner

Instead of fragile shell scripts, `runner/evaluate.py` orchestrates all three languages through a single deterministic CLI and emits both machine-readable JSON (`results/summary.json`) and a human-readable report (`BENCHMARK_REPORT.md`):

- **Python (`22 tasks`, `177 tests`):** Uses an environment-switched dynamic module loader (`CODEJUDGE_IMPL=reference|valid_alt|flawed_subtle`, registering modules in `sys.modules` prior to execution so `@dataclass` works cleanly with postponed annotations) executed via `pytest -q --tb=line`.
- **C++17 (`15 tasks`, `131 assertions`):** Compiles `tests.cpp` fresh per variant with `clang++ -std=c++17 -O2 -Wall -Wextra -DCODEJUDGE_HEADER="<variant>.hpp"` in a temporary directory and parses exact `TESTS_PASSED` / `TESTS_FAILED` counts.
- **TypeScript (`13 tasks`, `104 tests`):** First runs `tsc --noEmit` with `strict: true` and `noUncheckedIndexedAccess: true` across **all** reference and candidate files, then executes `vitest run --reporter=json` per variant.

```bash
python3 runner/evaluate.py --all \
  --output results/summary.json \
  --report BENCHMARK_REPORT.md
```

A companion `Dockerfile` and `.github/workflows/ci.yml` guarantee identical execution outside my local workstation.

---

## 3. Verified Results Snapshot

Across the full 50-task suite (`v1.1.0`):

| Language | Tasks | Automated Tests | Reference Pass | Valid Alt Pass | Flawed Subtle Caught | Total Verified Runs |
| :--- | ---: | ---: | :---: | :---: | :---: | :---: |
| Python 3 | 22 | 177 | 22/22 | 22/22 | 22/22 | 66/66 |
| C++17 | 15 | 131 | 15/15 | 15/15 | 15/15 | 45/45 |
| TypeScript | 13 | 104 | 13/13 | 13/13 | 13/13 | 39/39 |
| **Total** | **50** | **412** (+20 meta) | **50/50** | **50/50** | **50/50** | **150/150** |

Running `runner/calibration.py` across all 50 flawed candidates quantifies **Pass-Rate Blindness** directly: **`48/50` (`96.0%`)** of subtly flawed solutions pass `>= 50%` of the task's tests (mean pass ratio **`60.82%`**, peak **`81.82%`** on `cpp_15_monotonic_percentile_tracker` passing `9/11` checks before failing `uint64_t` mean overflow and exact nearest-rank indexing), yet **100% (`50/50`)** are caught by our discriminative invariant checks:
- `py_01_idempotent_tx_sync`: `flawed_subtle` passes **7/9 tests**, failing only on same-amount/same-timestamp distinct purchases and equal-timestamp tombstone dominance.
- `cpp_02_fixed_point_money`: `flawed_subtle` passes **8/13 checks**, failing on Banker's half-even rounding ties, 53-bit `double` precision loss above `2^53`, and `INT64_MIN * -1`.
- `ts_05_checkout_state_machine`: `flawed_subtle` passes **6/8 tests**, failing on cumulative partial over-refunds and voiding already-captured payments.

---

## 4. Lessons Learned Building Evaluation Rubrics

Writing grading rubrics alongside executable tests exposed three practical rules:
1. **Every tested edge case must appear in `problem.md`.** Whenever a test failed on `valid_alt`, the root cause was almost always an unstated specification detail (such as tie-breaking order or inclusive vs. exclusive window endpoints), not a bad candidate.
2. **Attach fail-closed caps to silent data-loss and security bugs.** A transaction sync engine that silently drops duplicate-amount coffee purchases should not score 80/100 simply because 7 of 9 tests passed.
3. **Separate reproducibility from grading opinion.** Locking deterministic pass/fail harnesses first leaves human reviewers free to focus rubric calibration on architecture, clarity, and spec completeness (`docs/PEER_REVIEW_PROTOCOL.md`).

Full source code, Docker setup, and verified run outputs are available in [CodeJudge-Lab](https://github.com/Shoaib-Bin-Rashid/codejudge-lab).
