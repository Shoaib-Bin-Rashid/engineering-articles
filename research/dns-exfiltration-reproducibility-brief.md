# DNS Data Exfiltration Detection — Reproducibility & Data-Leakage Audit Brief

- **Author:** Shoaib Bin Rashid (Department of Computer Science & Engineering, RUET)
- **Research Status:** Active Undergraduate B.Sc. Thesis (Progress Report Submitted; Final Generalization Study & Manuscript in Preparation — **not yet submitted or published**)
- **Primary Dataset Audited:** `BCCC-CIC-Bell-DNS-2024` (557,842 flow records across 18 CSV partitions)

---

## 1. Research Problem
DNS tunneling and data exfiltration encode outbound payload bytes inside DNS query labels (`QNAME`) to bypass standard perimeter firewalls. Published machine learning detectors routinely report >99.5% accuracy on benchmark CSVs, yet frequently degrade sharply in live enterprise deployment.

This research investigates **why** published offline metrics overstate real-world reliability, focusing on three measurable failure sources:
1. Undocumented row filtering (`dropna()` selection bias) during preprocessing.
2. Feature leakage from identity/temporal metadata and exact-predictor overlap across random train/test splits.
3. Fragility under lexical and entropy-mimicry evasion when models over-rely on single L7 string features.

---

## 2. Empirical Data Audit Findings

### 2.1 Feature Hygiene & Leakage Stripping
Auditing all 18 CSV files of `BCCC-CIC-Bell-DNS-2024` ($N = 557,842$ total flows) identified **16 identity and temporal metadata columns** that leak capture provenance rather than DNS exfiltration behavior. Removing them leaves **105 leakage-free candidate features**.

### 2.2 Exposing the 33.64% `dropna()` Selection Bias
Of the 557,842 total records:
- **370,189 records (Scope A)** contain parsed Layer-7 DNS query features.
- **187,653 records (33.64%)** are unparsed transport-layer rows labeled `"not a dns flow"`, which include **70,949 of 188,931 benign flows (37.553%)**.

An undocumented `df.dropna()` silently drops one-third of the corpus and evaluates models only on clean L7 rows (Scope A). When evaluated on the full unpruned dataset (Scope B, $N = 557,842$), single-feature `character_entropy` linear baselines degrade drastically because benign and attack records inside the 187,653 unparsed subset share identical physical flow medians (`duration = 0.4104 s`, `packets_numbers = 2.0`, `total_bytes = 174.0 B`), establishing an irreducible Scope B Bayes-error floor of **37.553% FPR** across tested tabular imputation strategies unless unparsed non-DNS transport packets are triaged before ML scoring.

### 2.3 Reproducible Baseline Verification & Split Discipline
To control for train/test contamination during baseline verification:
- Executed **7 ML baseline pipelines** across **84 CPU fits** (70 cross-validation rows and 28 evaluation metric rows) comparing standard random splits against predictor-group cross-validation.
- Verified deterministic reproduction between local runs and pinned Kaggle Cloud CPU execution across **68 hashed output artifacts** (maximum probability score delta: `2.22e-16`).
- Preserved negative findings transparently rather than omitting them (for example, Gaussian Naive Bayes exhibited a zero-recall threshold failure under calibration and remains explicitly documented).

### 2.4 Feature-Budget & Edge Timing Trade-offs
Evaluating inline edge constraints at 10 Gbps line rate (`14.88M pps`, `67.2 ns` per-packet budget):
- Stateless query-only `k=8` feature budgets maintain a flat **45 KiB** memory footprint and run in **19.32 microseconds** on Packet 1, whereas stateful 104-feature flow tables grow to **114.4 MB** at 100k concurrent flows and **572.2 MB** at 500k concurrent flows.
- Under single-vector entropy spoofing on nested dev holdout ($N_{\text{eval}} = 51,762$), single-feature linear baselines and narrow `k=2` models collapsed to **0.00% recall**, while broader `k=8` gradient-boosted trees retained **99.88% recall** on the tested synthetic mimicry suite.

---

## 3. Explicit Scope Limitations (Honest Scientific Disclosure)
Per strict academic integrity standards, the following limitations remain open until final thesis defense and external dataset validation:
1. **Previously Exposed Corpus:** Current development baselines operate on `BCCC-CIC-Bell-DNS-2024`. Predictor-group isolation controls exact raw feature equality, not independent capture sessions or unseen enterprise domains.
2. **Synthetic Evasion Scope:** Feature-space evasion stress tests demonstrate sensitivity boundaries on the benchmark corpus; they do not by themselves prove resistance against live interactive DNS tunneling frameworks in production networks.
3. **Final Model Selection Pending:** No final deployment model is locked yet; independent external dataset testing is scheduled strictly after shortcut auditing and final model freeze.
4. **Publication Status:** This work is an active undergraduate thesis with a completed progress report. It has **not** yet been submitted to or accepted by a peer-reviewed journal or conference.
