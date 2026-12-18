# Lessons from Exhaustively Testing 3,840 Application Power States

Most desktop utility bugs do not happen in the main feature — they happen in the **interactions between modes**. In a macOS keep-awake utility, what should happen if a user enables *Always Awake*, sets a *Battery Safety Cutoff* of 30%, starts a *1-hour Timed Awake* session, unplugs the MagSafe charger at 28% battery, and toggles *Keep Display Awake* while a lid-close event fires?

When I built **[MacPulse](https://github.com/Shoaib-Bin-Rashid/MacPulse)** (a native Objective-C, AppKit, and IOKit macOS menu-bar utility), writing a handful of manual integration tests was clearly insufficient for a daemon that holds kernel power assertions (`IOPMAssertionCreateWithName`). A leaked assertion silently drains a laptop battery overnight; an improperly dropped assertion interrupts long builds or downloads.

Here is how separating pure decision logic from IOKit side effects made it possible to verify **all 3,840 discrete power states exhaustively** and stress-test **5,000 concurrent lock transitions** without touching live kernel sleep settings during unit runs.

---

## 1. Separate the Pure Arbiter from IOKit Side Effects

The core architectural decision in MacPulse was splitting power management into three single-responsibility components:

1. **`MPPowerSourceMonitor` (Zero-Polling Telemetry):** Registers a CoreFoundation run-loop callback via `IOPSNotificationCreateRunLoopSource`. Instead of waking the CPU every few seconds on a timer to poll battery state, macOS notifies the app only when AC/battery state or charge percentage actually changes.
2. **`MPPriorityArbiter` (Pure Deterministic State Machine):** Accepts an immutable snapshot of inputs — mode flags, timer active/expired status, AC power state, battery percentage, safety cutoff threshold, and display-sleep preference — and deterministically outputs the exact desired system/display assertion state.
3. **`MPPowerManager` (Thread-Safe IOKit Executor):** Guards `PreventUserIdleSystemSleep` and `PreventUserIdleDisplaySleep` kernel assertions with `os_unfair_lock`, applying only the delta between the previous and desired arbiter output and guaranteeing assertion release on termination signals (`SIGTERM`/`SIGINT`).

Because `MPPriorityArbiter` has zero IOKit or UI dependencies, it can be evaluated thousands of times in milliseconds with 100% determinism.

---

## 2. Defining a Strict Precedence Contract

Ambiguity between overlapping settings is the root of most utility bugs. MacPulse locks a strict precedence chain:

```text
Always Awake (when AC connected OR battery >= safety cutoff)
  > Timed Awake (active countdown, subject to safety cutoff on battery)
    > Smart Awake (active only while AC charger is connected)
      > Disabled
```

Every combination of inputs must map to one unambiguous assertion outcome `(systemAwake, displayAwake)` plus a clear UI reason string explaining *why* keep-awake is active or paused (for example, paused due to battery safety cutoff).

---

## 3. Why Exhaustive State-Matrix Testing Beats Example-Based Tests

Instead of hand-picking 15 test cases, the built-in `--selftest` runner (`MPSelfTestRunner`) enumerates the **Cartesian product** of input state dimensions:
- Power mode combinations (Always / Timed / Smart / Disabled)
- AC power connected vs. on battery
- Battery percentage buckets across cutoff boundaries (below cutoff, exact cutoff `battery == cutoff`, above cutoff, 100%)
- Safety cutoff thresholds (`10%`, `20%`, `30%`, `40%`, `50%`, disabled)
- Display-sleep preference toggles and timer states

Across all **3,840 combinations**, the verifier asserts universal invariants rather than duplicating the arbiter code:
1. **Battery Safety Invariant:** Whenever on battery and `battery < safetyCutoff` (with cutoff enabled), keep-awake MUST yield (unless explicitly overridden by a rule documented in spec) so the Mac never drains to 0% unintentionally.
2. **Display-Implies-System Invariant:** `PreventUserIdleDisplaySleep` is never held without consistent system sleep intent.
3. **Deterministic Idempotence:** Evaluating the same snapshot twice produces identical decisions and triggers zero redundant IOKit create/release syscalls.

---

## 4. Catching Concurrency & Lifecycle Edge Cases

Pure state verification alone is not enough when UI clicks, timer ticks, and IOKit callbacks interact:
- **5,000-Operation Concurrency Stress Test:** 10 worker threads concurrently drive `MPPowerManager` transitions under `os_unfair_lock`, verifying zero assertion ID leaks and exact final state cleanup.
- **98 Automated E2E Checks (`Tests/run_e2e_tests.sh`):** Validate CLI `--selftest`, preference persistence, build packaging, universal binary slice integrity (`arm64` + `x86_64`), and clean shutdown with zero lingering `pmset -g assertions` leaks.

---

## Key Takeaway

Whenever a piece of software manages stateful hardware or external side effects (power assertions, network locks, payment transitions), **extract the decision matrix into a pure function first**. Once the arbiter is pure, exhaustive state-space verification turns subtle multi-flag interactions from production mysteries into deterministic millisecond checks.

Explore the implementation and verification methodology in [MacPulse](https://github.com/Shoaib-Bin-Rashid/MacPulse).
