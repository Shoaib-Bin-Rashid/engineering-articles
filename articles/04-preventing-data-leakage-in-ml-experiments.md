# Preventing Data Leakage and Selection Bias in ML Security Experiments

In applied machine learning for cybersecurity, a 99.8% offline accuracy score often hides a methodological bug rather than a genuine detection breakthrough. During my undergraduate thesis research at RUET CSE on **DNS Data Exfiltration Detection** (`BCCC-CIC-Bell-DNS-2024`, 557,842 flow records across 18 CSV partitions), auditing the dataset before training models uncovered three structural traps that routinely inflate published benchmark numbers.

---

## 1. Trap #1: Identity and Temporal Metadata Leakage

Raw network-capture CSVs frequently bundle capture provenance alongside traffic features — timestamps, flow IDs, source/destination IP identifiers, or session artifacts. If left in the feature matrix, tree ensembles quickly memorize capture-window boundaries instead of learning DNS exfiltration behavior.

**What we audited and enforced:**
- Audited every feature column across all 18 CSV files of `BCCC-CIC-Bell-DNS-2024`.
- Explicitly stripped **16 identity and temporal leakage columns**, locking a leakage-free candidate set of **105 features** before any baseline training or cross-validation split.

---

## 2. Trap #2: Silent `dropna()` Selection Bias (The 33.64% Missing Slice)

The largest surprise came from inspecting missing values rather than blindly running `df.dropna()`.

Across the **557,842** total records in `BCCC-CIC-Bell-DNS-2024`:
- **370,189 flows** (Scope A) contain parsed Layer-7 DNS query features.
- **187,653 flows (33.64%)** are labeled `"not a dns flow"` — unparsed transport rows lacking L7 DNS fields. Crucially, those dropped rows include **70,949 of 188,931 benign records (37.553% of all benign traffic)**.

When a preprocessing script calls `df.dropna()` without documenting the cohort reduction:
1. Offline accuracy looks near-perfect on the clean 370,189-row subset (Scope A).
2. In production (Scope B, all 557,842 flows), single-feature entropy baselines degrade sharply because benign and attack records inside the 187,653 unparsed subset share identical physical transport medians (`duration = 0.4104 s`, `packets_numbers = 2.0`, `total_bytes = 174.0 B`).
3. No tabular imputation trick fixes that indistinguishability: across tested imputation methods, the unparsed slice creates an irreducible **37.553% benign false-positive floor** unless non-DNS transport packets are triaged before ML feature extraction.

**Engineering rule:** Always log exact row counts before and after every filter step, report class-conditional drop rates, and evaluate both clean (Scope A) and unpruned (Scope B) cohorts explicitly.

---

## 3. Trap #3: Random Splits with Exact-Predictor Overlap

Standard stratified random K-fold splits scatter identical or near-identical feature rows across both training and validation folds. A model that memorizes exact predictor vectors scores artificially high on random splits while struggling on unseen distributions.

**How we controlled it during baseline verification:**
- Built **7 baseline pipelines** executed across **84 CPU fits** comparing random splits against **predictor-group cross-validation** so identical normalized predictor rows cannot appear in both train and validation partitions.
- Verified deterministic parity between local runs and pinned Kaggle Cloud CPU runs across **68 SHA-256-hashed output artifacts** (maximum probability score difference: `2.22e-16`).
- Recorded negative results honestly instead of dropping inconvenient baselines — for example, Gaussian Naive Bayes suffered a zero-recall calibration threshold failure and remains preserved in the evaluation ledger.

---

## 4. Documenting What a Baseline Does *Not* Prove

Scientific rigor requires stating boundary conditions explicitly alongside metrics:
- Predictor-group isolation eliminates exact feature-vector duplication between folds, **not** domain-level or capture-session shift across entirely independent networks.
- Feature-space evasion tests (such as entropy spoofing, where single-feature linear baselines and narrow `k=2` models dropped to `0.00%` recall while `k=8` LightGBM retained `99.88%` recall on our nested dev holdout) measure feature sensitivity on the audited corpus — they do not replace evaluation against live interactive tunneling captures on unseen datasets.

Treat every ML experiment like a security audit: inspect what was dropped, verify what leaked across splits, hash your artifacts, and report negative results and scope limits up front.
