# Calibrating Human & LLM Code Judges: Kappa, Alpha, Position Bias, and Pass-Rate Blindness

Building deterministic unit tests is only half of software evaluation engineering. When teams evaluate AI coding agents across open-ended refactors, architectural trade-offs, or rubric-scored pull requests, **the judge itself becomes a measurement instrument** — and uncalibrated judges quietly poison benchmark leaderboards and RLHF preference datasets.

To quantify evaluation reliability without heavy statistical frameworks, I implemented a zero-dependency calibration engine ([`runner/calibration.py`](https://github.com/Shoaib-Bin-Rashid/codejudge-lab/blob/main/runner/calibration.py)) in [CodeJudge-Lab v1.1.0](https://github.com/Shoaib-Bin-Rashid/codejudge-lab), verified by 14 analytical unit tests (`tests/test_calibration.py`). Here are the four quantitative diagnostics every evaluation pipeline should run before trusting judge scores.

---

## 1. Nominal Pass/Fail Agreement: Cohen's Kappa

Raw percentage agreement is misleading when pass/fail classes are imbalanced. If 90% of submissions fail, two random raters who both predict `FAIL` 90% of the time agree 82% of the time by pure chance.

Cohen's Kappa corrects for chance agreement:

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$

In CodeJudge-Lab's 20-task **synthetic calibration demonstration fixture** (`data/calibration_annotations.jsonl` — synthetic data used to test the statistical formulas, not an independent human-rater panel), `runner/calibration.py` computes **`cohens_kappa_pass_fail = 0.8936`** (exceeding our `>= 0.80` formula-check gate).

---

## 2. Ordinal Rubric Calibration: Quadratic Weighted Kappa & Krippendorff's Alpha

Binary verdicts hide grading drift on 0–100 rubrics. A disagreement between `90` and `92` is negligible; a disagreement between `25` and `85` means the rubric lacks objective fail-closed caps.

- **Quadratic Weighted Kappa (QWK)** penalizes disagreements proportionally to `(a - b)^2`, using exact variance identity `E[(A - B)^2] = Var(A) + Var(B) + (E[A] - E[B])^2` to avoid floating-point instability. On the calibration set: **`QWK = 0.9958`**.
- **Krippendorff's Alpha** generalizes beyond two raters to arbitrary `N`-rater panels and natively handles sparse/missing ratings (`None` cells when not every reviewer grades every task). On our 3-rater panel: **`alpha = 0.9969`**.

---

## 3. Detecting Pairwise LLM-as-a-Judge Position Bias

Pairwise A/B comparison ("Is Implementation A better than Implementation B?") is widely used for model ranking — and notoriously vulnerable to **first-position preference bias**, where an LLM judge prefers whichever candidate appears first regardless of code quality.

The fix is mandatory **order-swapped evaluation**: evaluate `(cand_1 as A, cand_2 as B)` and `(cand_2 as A, cand_1 as B)`. A consistent judge MUST satisfy:
- `forward == "A"` iff `swapped == "B"`
- `forward == "B"` iff `swapped == "A"`
- `forward == "TIE"` iff `swapped == "TIE"`

`detect_position_bias()` flags any judge whose flip rate exceeds `15%` OR whose Position-A win share deviates from `50%` by more than `15%`. In our calibration dataset, `19/20` pairs are consistent (`95.0%`, Position-A share `50.0%`, `bias_flag = False`), while unit tests verify that a first-position-biased judge (`87.5%` Position-A wins, `75%` flip rate) triggers `bias_flag = True`.

---

## 4. Empirical Pass-Rate Blindness Across 50 Real Benchmark Tasks

The single sharpest result from running `runner/calibration.py` against CodeJudge-Lab's real `results/summary.json` is **Pass-Rate Blindness**:

- **Total subtly flawed candidates audited:** `50`
- **Flawed candidates passing `>= 50%` of unit tests:** **`48 / 50` (`96.0%`)**
- **Mean naive test pass ratio of flawed candidates:** **`60.82%`**
- **Peak naive test pass ratio of a flawed candidate:** **`81.82%`** (`cpp_15_monotonic_percentile_tracker` passes `9/11` checks while wrapping `uint64_t` sums and shifting nearest-rank percentiles by one!)

| Task ID | Language | Tests Passed by Flawed Candidate | Naive Pass Ratio | Critical Invariant Violated |
| :--- | :---: | :---: | :---: | :--- |
| `cpp_15_monotonic_percentile_tracker` | C++17 | `9/11` | `81.8%` | `uint64_t` mean overflow & floor percentile shift |
| `cpp_11_base64url_codec` | C++17 | `7/9` | `77.8%` | Non-zero trailing pad bits (RFC 4648 malleability) |
| `cpp_14_bloom_filter_double_hash` | C++17 | `7/9` | `77.8%` | Embedded NUL truncation via `c_str()` & silent merge mismatch |
| `py_01_idempotent_tx_sync` | Python | `7/9` | `77.8%` | Silent financial data loss on same-amount/timestamp purchases |

**Takeaway:** Scoring AI code by raw `% tests passed` rewards plausible bugs with `75–82%` scores. Production evaluation rubrics must pair **discriminative invariant tests** with **fail-closed score caps** and **automated judge calibration**.
