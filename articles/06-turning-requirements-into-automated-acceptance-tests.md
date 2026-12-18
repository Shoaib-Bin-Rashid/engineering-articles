# Turning Product Requirements into Automated Acceptance Tests

Most requirements documents rot within two weeks of kickoff because they live in static prose detached from executable checks. Conversely, many test suites assert low-level implementation details while missing the actual user workflows and security boundaries stakeholders care about.

Across three real engineering efforts — **Everly** (41 Gherkin acceptance scenarios mapped to an SRS baseline), **RUET Portal QA** (30 parallel Playwright + Pytest tests auditing 5 live institutional portals), and **[secqa](https://github.com/Shoaib-Bin-Rashid/security-reporting-qa-showcase)** (requirement-traceable security QA harness) — converting prose requirements directly into deterministic acceptance tests consistently caught real defects before or during production auditing.

---

## 1. Start with Testable Given / When / Then Contracts

Vague requirement: *"The portal should handle invalid login attempts safely and stay responsive."*

Executable acceptance scenario (Gherkin style, as codified in `Everly`'s `EV-AC-001` baseline):

```gherkin
Scenario: Rejected credentials return uniform error without leaking account existence
  Given an unauthenticated user on the login form
  When the user submits an unknown username or an incorrect password
  Then the response displays a generic authentication error message
  And no stack trace, SQL error, or internal server banner is exposed in the DOM
  And the response completes within the defined latency budget
```

When every requirement carries a stable ID (`REQ-AUTH-01`, `AC-014`), two things happen immediately:
1. Ambiguities surface *before* coding (what is the exact latency threshold? what counts as an exposed server banner?).
2. Every test case maps 1:1 to a requirement ID, making coverage gaps visible at a glance.

---

## 2. Page Object Model (POM) + Parallel Execution in Practice

In **RUET Portal QA**, we needed repeatable functional, latency, and security regression checks across five live university web portals (`accounts`, `admission`, `alumni`, `career`, `apply-certificate`).

Key architectural choices:
- **Page Object Model (`pages/`):** Encapsulated portal selectors and navigation helpers away from test assertions (`tests/`), so a UI layout tweak fixes one page object instead of 30 test files.
- **Parallel Execution (`pytest-xdist` with 8 workers):** Executed all **30 end-to-end tests** across the five portals in **~9.67 seconds** rather than minutes, keeping CI feedback fast enough to run on every commit.
- **Security Checks Inside QA Pipelines:** Alongside form validation and availability checks, automated DOM and header assertions audited for injected outbound links and exposed legacy server headers — automatically flagging **17 hidden black-hat SEO defacement links** and **PHP 5.6.40** version disclosure, and compiling findings directly into structured executive PDF reports.

---

## 3. Closing the Loop: Requirement-to-Retest Traceability

In security QA and VAPT work, finding a defect is only half the workflow — proving that a developer's patch actually resolved the original failure condition *without regressing* is equally critical.

In **[security-reporting-qa-showcase (`secqa`)](https://github.com/Shoaib-Bin-Rashid/security-reporting-qa-showcase)**, this traceability is modeled explicitly as code:
- Every QA check (`QACheck`) carries a `requirement_id`, `page_object`, `category` (`functional`, `security`, `latency`, `accessibility`), and expected invariant.
- Every security finding tracks deterministic retest state transitions (`FIXED`, `PARTIALLY_FIXED`, `STILL_VULNERABLE`, `REGRESSED`, `BLOCKED`) evaluated directly against the **original failure condition** — catching regressions automatically if a previously fixed finding re-triggers after a later deploy.
- Confidentiality sanitization checks run automatically before report export to block accidental raw bearer tokens, private keys, or internal markers from leaving the pipeline.

---

## 4. Practical Pattern for Any Engineering Team

1. **Assign stable IDs** to every functional and security requirement before writing code.
2. **Isolate UI/API plumbing** in Page Objects or typed client wrappers so acceptance tests read like plain specifications.
3. **Include negative security invariants** (access control, formula injection, error-leak checks) in the same automated suite as happy-path workflows.
4. **Automate retest verification** against the exact original failure input whenever closing a bug or security finding.

Executable examples of requirement traceability, POM test definitions, and automated retest state machines are available in [security-reporting-qa-showcase](https://github.com/Shoaib-Bin-Rashid/security-reporting-qa-showcase).
