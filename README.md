# Engineering Articles & Research Notes — Shoaib Bin Rashid

Technical write-ups grounded directly in verified implementations, automated test suites, and empirical benchmarks across AI code evaluation, systems testing, offline-first product engineering, and security/ML research.

## Articles

| # | Title | Primary Project / Evidence | File |
| :---: | :--- | :--- | :--- |
| 1 | **How I Built a Reproducible Multi-Language Code Evaluation Benchmark** | [CodeJudge-Lab v1.1.0](https://github.com/Shoaib-Bin-Rashid/codejudge-lab) (50 tasks, 412+20 tests, 150 runs) | [01-reproducible-code-evaluation-benchmark.md](articles/01-reproducible-code-evaluation-benchmark.md) |
| 2 | **Evaluating AI-Generated Code Beyond Passing Happy-Path Tests** | [CodeJudge-Lab v1.1.0](https://github.com/Shoaib-Bin-Rashid/codejudge-lab) (96.0% pass-rate blindness + 7-category taxonomy) | [02-evaluating-ai-code-beyond-passing-tests.md](articles/02-evaluating-ai-code-beyond-passing-tests.md) |
| 3 | **Lessons from Exhaustively Testing 3,840 Application Power States** | [MacPulse v1.0.0](https://github.com/Shoaib-Bin-Rashid/MacPulse) (Objective-C, AppKit, IOKit) | [03-lessons-from-testing-3840-application-states.md](articles/03-lessons-from-testing-3840-application-states.md) |
| 4 | **Preventing Data Leakage and Selection Bias in ML Security Experiments** | DNS Data Exfiltration Thesis & [ml-leakage-audit-kit](https://github.com/Shoaib-Bin-Rashid/ml-leakage-audit-kit) | [04-preventing-data-leakage-in-ml-experiments.md](articles/04-preventing-data-leakage-in-ml-experiments.md) |
| 5 | **Designing Reliable Offline Synchronization for a Personal Finance App** | Spendly (Expo/TypeScript, SQLite, Supabase RLS) | [05-reliable-offline-sync-for-expense-tracker.md](articles/05-reliable-offline-sync-for-expense-tracker.md) |
| 6 | **Turning Product Requirements into Automated Acceptance Tests** | [qa-acceptance-lab](https://github.com/Shoaib-Bin-Rashid/qa-acceptance-lab), RUET Portal QA, [secqa](https://github.com/Shoaib-Bin-Rashid/security-reporting-qa-showcase) | [06-turning-requirements-into-automated-acceptance-tests.md](articles/06-turning-requirements-into-automated-acceptance-tests.md) |
| 7 | **Calibrating Human & LLM Code Judges: Kappa, Alpha, Position Bias, and Pass-Rate Blindness** | [CodeJudge-Lab v1.1.0](https://github.com/Shoaib-Bin-Rashid/codejudge-lab) (`runner/calibration.py`, `docs/CALIBRATION_REPORT.md`) | [07-calibrating-ai-code-judges-kappa-alpha-position-bias.md](articles/07-calibrating-ai-code-judges-kappa-alpha-position-bias.md) |
| 8 | **Differential Oracle Testing for Algorithms and SQL Query Plans** | [engineering-design-and-debugging-lab v1.1.0](https://github.com/Shoaib-Bin-Rashid/engineering-design-and-debugging-lab) & [sql-systems-eval-lab v1.0.0](https://github.com/Shoaib-Bin-Rashid/sql-systems-eval-lab) | [08-differential-oracle-testing-for-algorithms-and-sql.md](articles/08-differential-oracle-testing-for-algorithms-and-sql.md) |

## Research Notes
- [DNS Data Exfiltration Detection — Reproducibility & Data-Leakage Audit Brief](research/dns-exfiltration-reproducibility-brief.md) *(Active undergraduate thesis; progress report submitted, manuscript in preparation — not yet published)*

## Editorial Standard
Every metric, test result, and failure mode cited in this repository corresponds to verifiable code, automated tests, or audited research artifacts. Synthetic illustrative examples are explicitly labeled wherever used.
