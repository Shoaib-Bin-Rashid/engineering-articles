# Designing Reliable Offline Synchronization for a Personal Finance App

Offline-first personal finance apps fail in subtle ways the moment a user edits expenses on a phone with spotty mobile data and later opens the app on a second device. Two floating-point rounding slips create penny drift; a naive timestamp comparison resurrects a deleted transaction; a transient 503 error quarantines valid ledger writes forever.

While building **Spendly** (an offline-first, calculator-first expense and multi-wallet tracker built with Expo, strict TypeScript, local SQLite, and Supabase Postgres with Row-Level Security), three rounds of adversarial architecture review exposed concrete sync and financial invariants that every local-first app needs.

---

## 1. Zero Floating-Point Money & Exact BigInt Rational Entry

Spendly's home screen is a live calculator (`60 + 20`, `100 / 3 * 3`). Standard JavaScript IEEE-754 floats turn `0.1 + 0.2` into `0.30000000000000004` and `(1 / 3) * 3` into rounding drift.

**Solution:**
- All stored amounts use **integer minor units** only (never floating-point currency).
- The calculator expression evaluator (`src/domain/calculator.ts`) computes intermediate results using **exact `BigInt` rational fractions (`numerator / denominator`)** reduced by GCD, rounding to integer minor units only at the final commit step.
- Calendar dates are strictly validated (`isValidCalendarIsoDate()` rejects impossible dates like `2026-02-31` rather than letting JavaScript's `Date` silently roll them into March).

---

## 2. Pull-Before-Push with Server-Clock Watermarks

A common offline-sync mistake is tracking the sync watermark using the client device's local clock (`new Date().toISOString()`). Mobile clocks drift routinely by seconds or minutes; a fast client clock skips remote edits written by slower devices.

**Spendly's sync protocol (`src/data/sync.ts`):**
1. **Pull-before-push:** Fetch paginated remote changes (1,000-row pages) *before* pushing local dirty mutations so conflict resolution sees the latest server state.
2. **Per-table server-clock watermarks:** Advance each table's watermark strictly from the server-assigned timestamp returned by Postgres, never the client wall clock.
3. **Numeric `Date.parse()` LWW comparison:** Never compare ISO-8601 strings lexicographically (mixed timezone offsets break string order). Always parse into numeric epoch milliseconds.

---

## 3. Tombstone-Only Deletes & Preventing Soft-Delete Resurrection

Hard `DELETE` breaks offline sync: if Device A deletes a transaction while Device B is offline, Device B will blindly push the "missing" row back on reconnect.

- Both local SQLite and Supabase Postgres RLS (`0001_init_spendly.sql`) disallow hard deletes and use soft-delete tombstones (`deleted_at`).
- Local user edits go strictly through `updateLocal*IfActive` guards so an in-flight UI edit cannot accidentally resurrect a row that was just soft-deleted by sync.
- Restoring a transaction checks that its parent wallet is still active first.

---

## 4. Deterministic-Only Error Quarantine

When pushing dirty local mutations to Supabase, not all errors are equal:
- **Transient failures** (network timeout, HTTP 5xx, offline radio): MUST remain queued for retry on the next sync cycle. Quarantining them causes silent permanent sync loss.
- **Deterministic schema/RLS rejections** (Postgres/PostgREST codes matching `/^(22|23|42501|PGRST)/`, such as check-constraint or foreign-key violations): will never succeed on blind retry and must be quarantined cleanly so one poisoned row cannot head-of-line-block the rest of the user's ledger.

---

## 5. Multi-Tenant RLS & Account-Switch Hygiene

On shared or multi-account devices, switching accounts without wiping local cached rows leaks User A's transactions into User B's sync push:
- `authEpochRef` guards against async sign-out races so an in-flight sync from Session 1 cannot commit into Session 2's local state.
- `clearAllLocalData()` wipes local wallets and transactions on account switch while preserving non-sensitive UI preferences (`ui_theme`).
- Supabase Postgres enforces composite same-tenant foreign keys `(wallet_id, user_id)` and strict RLS (`auth.uid() = user_id`), ensuring cross-tenant writes fail at the database layer even if a client payload is tampered with.

---

## Summary of Non-Negotiable Local-First Invariants

1. Store money strictly as integer minor units; evaluate expressions with exact rational arithmetic.
2. Sync pull-before-push using server-clock watermarks and numeric `Date.parse()` LWW comparisons.
3. Enforce tombstones end-to-end and guard every local mutation against soft-deleted rows.
4. Separate deterministic rejection quarantine from transient network retry queues.
5. Guard financial submit actions with synchronous refs to eliminate mobile double-tap duplicates.
