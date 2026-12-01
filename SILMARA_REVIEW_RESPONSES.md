# Drafted Responses to Silmara's Review

**For Vinícius to post on PR #103**

---

## Response to Review (2026-11-03)

Hi @silmarahp, thank you for the thorough review. I've addressed all blocker and important issues. Here's the point-by-point response:

---

### Blocker #1: Privacy Bypass in Archive Config

**Your finding:** `oteru-collector-config.archive.yml` has no processors, bypassing privacy controls.

**Resolution:** ✅ **Removed archive profile from V1**  
Commit: `fcce560` - Removed `oteru-collector-config.archive.yml`

The archive profile is deferred to a future PR where it can be properly tested with privacy processors integrated. This keeps V1 focused on core cost aggregates.

---

### Blocker #2: HMAC Format Collision

**Your finding:** `IsMatch` regex allows collision attacks by accepting any `hmac:v1:<64 hex>` string.

**Resolution:** ✅ **Already fixed on main**  
Commit on main: `3a168b3` (CONTRACT_VERSION 3)

Main's privacy code removed the `IsMatch` check entirely. The `_hash_statement` function now only checks key presence via `_present()`, not payload format. Privacy infrastructure is on main (via #158), not duplicated in this PR.

---

### Blocker #3: Retention Leak in int_api_request_dedup

**Your finding:** Intermediate table materializes `actor_id` and `session_id` without TTL, allowing attribution reconstruction after `fct_cost_actor_daily` expires.

**Resolution:** ✅ **Added 90-day TTL to intermediate table**  
Commit: `966744e` - Added post_hook with TTL matching `actor_cost_ttl_days`

The intermediate table now expires on the same schedule as the actor daily fact, preventing retention leakage.

---

### Important #4: Test Fails When TTL Works

**Your finding:** `test_actor_daily_equals_daily` compares entire permanent history with 90-day actor fact, failing after retention expires even though that's expected.

**Resolution:** ✅ **Added date windowing to both sides**  
Commit: `de1e7f9` - Both actor and daily totals now filter to `>= today() - actor_cost_ttl_days`

Test now passes both before and after TTL expiration, while still detecting missing actor rows within the mandatory window.

---

### Blocker #5: Window Calculation Bug in fct_cost_trend

**Your finding:** `ROWS BETWEEN 6 PRECEDING` counts traffic rows, not calendar days, causing incorrect date references.

**Resolution:** ✅ **Removed cost trend view from V1**  
Commit: `fcce560` - Removed `fct_cost_trend.sql`

Calendar-based windowing with gap handling is too complex for V1. Deferred to future PR where it can be properly designed and tested.

---

### Blocker #6: Evidence Blocker in check_signals_e2e.sh

**Your finding:** `case_emit` accepts transport parameter but hardcodes `--transport http`, producing false evidence for [grpc] labeled cases.

**Resolution:** ✅ **Already fixed on main**  
Commit on main: `a749151`

Main already fixed this - `case_emit` now correctly uses `--transport "$transport"` on line 146. The merge brought in the fix.

---

### Important #7: Missing Make Targets

**Your finding:** Docs reference `make demo-privacy` and `make apply-privacy` but targets don't exist.

**Resolution:** ✅ **Noted in PR scope update**

Privacy infrastructure (including those targets) is now on main via #158. This PR focuses solely on cost aggregates (#45/#47). The PR body has been updated to reflect this separation.

---

### Important #8: observed_ts Not Observation

**Your finding:** Both `event_ts` and `observed_ts` receive same `Timestamp`, contradicting "first observation" semantics.

**Resolution:** ✅ **Fixed to use ObservedTimestamp**  
Commit: `f826947` - Changed `observed_ts` to use OTLP's `ObservedTimestamp` field

Now preserves real observation time for dedup semantics and allows detecting out-of-order/delayed arrivals.

---

### Blocker #9: Audit Always Reports Success

**Your finding:** `run_status` is constant 'success' even when dbt tests fail with exit code 1.

**Resolution:** ✅ **Removed audit macro from V1**  
Commits: `fcce560`, `817e87b` - Removed `log_run_audit.sql` and its reference in `dbt_project.yml`

False positive is worse than nothing. Deferred to future PR where status can be properly derived from dbt results.

---

### Additional Issue: Incomplete Events (VitorDCM)

**Finding:** dbt build failed with 5 `not_null` tests when incomplete `api_request` events (missing cost/token fields) were present.

**Resolution:** ✅ **Added filtering for complete events**  
Commit: `67f52e4` - `stg_api_request` now requires `cost_usd`, `input_tokens`, and `output_tokens`

Incomplete events are excluded from cost analytics. They can be tracked separately via `otel_logs` directly if needed.

---

## Summary of Changes

**Removed from V1 (deferred to future PRs):**
- Archive collector profile (privacy bypass)
- Cost trend view (window calculation bug)
- Audit macro (always success)

**Fixed in this PR:**
- Added 90-day TTL to `int_api_request_dedup`
- Fixed `test_actor_daily_equals_daily` with date windowing
- Fixed `observed_ts` to use `ObservedTimestamp`
- Added filtering for incomplete events

**Already fixed on main (via merge):**
- HMAC format collision (CONTRACT_VERSION 3)
- Transport parameter bug in `case_emit`
- Privacy infrastructure (now separate from cost aggregates)

**New HEAD:** `67f52e4`  
**Commits since review:** 10 (merge + 9 fixes/removals)

All blocker issues are resolved (fixed or feature removed). All important issues are addressed (fixed or documented). PR scope is now focused solely on core cost aggregates: `fct_cost_daily` and `fct_cost_actor_daily`.

Ready for re-review. 🙏
