# PR #103 Investigation and Update Report
**Date:** 2026-12-01  
**Branch:** `feat/45-47-cost-aggregates` (HEAD: 73b5243)  
**Target:** Merge origin/main, address Silmara's review, get CI green

## Executive Summary

PR #103 has been stalled since 2026-11-04 with CHANGES_REQUESTED from silmarahp and conflicts with main. The PR originally combined:
1. Cost aggregates for #45/#47 (fct_cost_daily, fct_cost_actor_daily, fct_cost_trend)
2. Privacy/HMAC infrastructure
3. Hooks bridge (split to #111)
4. Ingestor (split to #112)

**Current Status:**
- Privacy/HMAC code ALREADY LANDED ON MAIN (via #158 and other PRs)
- Hooks and ingestor already split out successfully
- **UNIQUE TO THIS PR:** Cost aggregate dbt models, retention scripts, cost fixtures/tests
- Main has advanced significantly: #158 (encrypt-v1), #86, #87, #91, #92, #151, #121-#127

## What Already Landed on Main

Comparing this branch vs origin/main reveals:

### Already on Main (should be dropped from #103):
1. **Privacy infrastructure**
   - `oteru-collector/privacy/compile.py` - CONTRACT_VERSION 3 on main
   - `oteru-collector/privacy/policy.json` 
   - `oteru-collector/hmacconverter/*` - All HMAC converter code
   - `docs/privacy.md` - Privacy documentation
   - Privacy tests in `oteru-collector/tests/`

2. **Split components**
   - `oteru-hooks/` (#111)
   - `oteru-ingestor/` (#112)

### Unique to #103 (cost aggregates for #45/#47):
1. **dbt cost models**
   - `oteru-dbt/models/fact/fct_cost_daily.sql`
   - `oteru-dbt/models/fact/fct_cost_actor_daily.sql`
   - `oteru-dbt/models/fact/fct_cost_trend.sql`
   - `oteru-dbt/models/intermediate/int_api_request_dedup.sql`
   - `oteru-dbt/tests/singular/test_actor_daily_equals_daily.sql`
   - `oteru-dbt/tests/singular/test_ttl_expiry.sql`
   - `oteru-dbt/macros/log_run_audit.sql`

2. **Cost retention scripts**
   - `scripts/check_cost_retention.sh`
   - `scripts/check_cost_retention_*.sh` (lib, actor_expiry_test, expiry_test, incremental_empty_test)
   - `scripts/apply_privacy.py`

3. **Cost fixtures and tests**
   - `oteru-emitter/tests/api_request_cost_expectations.py`
   - `oteru-emitter/tests/fixtures/api_request_cost_fixture.json`
   - `oteru-emitter/tests/test_api_request_fixture.py`
   - `oteru-dbt/tests/load_shifted_cost_fixture.py`

4. **Collector config additions**
   - `oteru-collector/oteru-collector-config.archive.yml` (archive profile)
   - `oteru-collector/clickhouse/views/stg_api_request.sql`
   - Updates to docker-compose for cost tracking

## Silmara's Review Comments (2026-11-03, commit 73b5243)

Review status: **CHANGES_REQUESTED**

### Blocker #1: Privacy Bypass in Archive Config
**File:** `oteru-collector/oteru-collector-config.archive.yml` (line 70)
**Issue:** Archive profile has no `processors` in any of the three pipelines, bypassing hash/mask/drop and HMAC key validation. Identity in clear text persists to debug/file/ClickHouse/awss3.
**Resolution needed:** Either add privacy processor chain to archive profile OR remove/disable archive profile from V1
**Status:** OPEN - needs fix or removal

### Blocker #2: HMAC Format Collision
**File:** `oteru-collector/privacy/compile.py` (line 94)
**Issue:** `IsMatch` regex allows any string matching `hmac:v1:<64 hex>` to skip transformation. Reproduced: sending `user.id=hmac:v1:...` as payload causes collision, can merge distinct actors' metrics.
**Root cause:** Control relies on received text format, not internal transformation state
**Resolution needed:** Use internal state tracking, not payload format matching
**Status:** OPEN - but file is now on main, may already be fixed in CONTRACT_VERSION 3

### Blocker #3: Retention Leak in int_api_request_dedup
**File:** `oteru-dbt/models/intermediate/int_api_request_dedup.sql` (line 25)
**Issue:** Table materializes `actor_id`, `session_id`, costs without TTL. After `fct_cost_actor_daily` expires (90d), attribution can still be reconstructed from intermediate layer.
**Resolution needed:** Define and test coherent retention for intermediate layer OR remove actor retention promise from V1
**Status:** OPEN - needs TTL or removal

### Important #4: Test Fails When TTL Works
**File:** `oteru-dbt/tests/singular/test_actor_daily_equals_daily.sql` (line 44)
**Issue:** Compares entire permanent history (`fct_cost_daily`) with 90-day actor fact. Reproduced: 91-day-old daily row with no actor match = test FAIL, even though that's expected after retention.
**Resolution needed:** Limit comparison to window where actor presence is mandatory
**Status:** OPEN - test logic needs date windowing

### Blocker #5: Window Calculation Bug in fct_cost_trend
**File:** `oteru-dbt/models/fact/fct_cost_trend.sql` (line 23)
**Issue:** `ROWS BETWEEN 6 PRECEDING` counts traffic rows, not calendar days. Reproduced: events on alternating days → `cost_7d_ago` on 2026-01-15 pointed to 2026-01-01 (14 days back, not 7).
**Resolution needed:** Calculate window by date, define zero-vs-absence for gap days, add test with gaps OR remove trend view from V1
**Status:** OPEN - needs date-based windowing or removal

### Blocker #6: Evidence Blocker in check_signals_e2e.sh
**File:** `scripts/check_signals_e2e.sh` (line 146)
**Issue:** `case_emit` accepts `transport` param but hardcodes `--transport http` in call. Reproduced: `[grpc]` labeled case passed with only HTTP receiver enabled.
**Resolution needed:** Use `$transport` variable in emitter call, prove disabling gRPC fails gRPC cases OR remove [grpc] labels from V1
**Status:** OPEN - script needs to honor transport parameter

### Important #7: Missing Make Targets
**File:** `docs/privacy.md` (line 50)
**Issue:** Docs reference `make demo-privacy` and `make apply-privacy` but targets don't exist. `privacy-config-check` and `e2e-privacy` also missing compared to #94.
**Resolution needed:** Add missing targets OR update docs to remove references OR note that privacy is now on main
**Status:** OPEN - but privacy is now on main, may need doc update only

### Important #8: observed_ts Not Observation
**File:** `oteru-collector/clickhouse/views/stg_api_request.sql` (line 17)
**Issue:** Both `event_ts` and `observed_ts` receive same `Timestamp` value. Reproduced: fixture with 30+ hour delay → 9/9 records had identical timestamps, contradicting dedup's "first observation" claim.
**Resolution needed:** Preserve real observation time OR revise contract/column name
**Status:** OPEN - needs ObservedTimestamp or rename

### Blocker #9: Audit Always Reports Success
**File:** `oteru-dbt/macros/log_run_audit.sql` (line 75)
**Issue:** `run_status` is constant `'success'`. Reproduced: `dbt test` with exit code 1 recorded as success in `audit_cost_runs`.
**Resolution needed:** Derive status from actual result, cover success/warning/error OR remove audit from V1
**Status:** OPEN - macro needs real status detection or removal

## Additional Issue from VitorDCM (2026-11-02)

**Issue:** dbt build failure with incomplete events
**Details:** After E2E replay with complete + incomplete `claude_code.api_request` events, `dbt build --full-refresh` failed 5 `not_null` tests and skipped 21 nodes. 8 records missing cost_usd_micros, input_tokens, output_tokens, cache_read/creation_tokens.
**Current:** `dbt run` creates models but bypasses tests
**Resolution needed:** Define handling for incomplete events (exclude/separate/fill), make `dbt build` pass, add scenario to CI
**Status:** OPEN

## Merge Status

**Merge started:** origin/main → feat/45-47-cost-aggregates

**Conflicts resolved:**
- ✅ Privacy infrastructure (hmacconverter, compile.py, policy tests) → used main's version
- ✅ .github/workflows/collector-ocb.yml → used main
- ✅ .gitleaksignore → used main
- ✅ docs/privacy.md → used main (privacy already on main)
- ✅ .github/workflows/ci.yml → merged, took main's new paths + collector-tests job
- ✅ manual.py test files → used main

**Conflicts remaining:**
- ⏳ Makefile
- ⏳ README.md
- ⏳ oteru-collector/.env.example
- ⏳ oteru-collector/docker-compose.yml
- ⏳ oteru-emitter/oteru_emitter/cli.py

## Action Plan

### Phase 1: Complete Merge ✅ IN PROGRESS
1. ✅ Merge origin/main → feat/45-47-cost-aggregates (NO rebase, NO force-push)
2. ⏳ Resolve remaining conflicts (Makefile, README, docker-compose, cli.py, .env.example)
3. ⏳ Drop duplicate privacy code that's already on main
4. ⏳ Commit merge

### Phase 2: Address Silmara's Blockers
Priority order (blockers first, then important):

**Blocker Issues (must fix or remove feature):**
1. **Archive profile privacy bypass** (#1)
   - Option A: Add processors to archive pipelines
   - Option B: Remove/comment out archive profile, defer to future PR
   - **RECOMMENDATION:** Option B - remove archive profile, too risky for V1

2. **int_api_request_dedup retention leak** (#3)
   - Option A: Add TTL to intermediate table
   - Option B: Remove actor retention promise
   - **RECOMMENDATION:** Option A - add same 90d TTL as actor_daily

3. **fct_cost_trend window bug** (#5)
   - Option A: Fix to use calendar date windowing
   - Option B: Remove fct_cost_trend from V1
   - **RECOMMENDATION:** Option B - remove trend view, too complex for V1

4. **check_signals_e2e.sh transport bug** (#6)
   - Fix: Use `$transport` variable in emitter command
   - **RECOMMENDATION:** Fix the script

5. **log_run_audit always success** (#9)
   - Option A: Derive real status from dbt result
   - Option B: Remove audit macro from V1
   - **RECOMMENDATION:** Option B - remove audit, false positive is worse than nothing

**Important Issues (fix preferred but can document):**
6. **Test fails when TTL works** (#4)
   - Fix: Add date windowing to test_actor_daily_equals_daily
   - **RECOMMENDATION:** Fix with `WHERE day_utc >= today() - 90`

7. **observed_ts not observation** (#8)
   - Fix: Use ObservedTimestamp from OTLP
   - **RECOMMENDATION:** Fix in stg_api_request view

8. **Missing make targets** (#7)
   - Already resolved: privacy is on main, update docs
   - **RECOMMENDATION:** Note in PR body that privacy is now separate

**HMAC collision** (#2):
   - Check if CONTRACT_VERSION 3 on main already fixes this
   - If not, file follow-up issue (privacy is now separate)

**Incomplete events** (VitorDCM):
   - Add NOT NULL constraints or COALESCE defaults
   - **RECOMMENDATION:** Add WHERE clause to filter incomplete events in stg_api_request

### Phase 3: Get CI Green
1. Run `make lint` and fix issues
2. Run `make test` locally and fix failures
3. Run `make pii-guard` and verify clean
4. Push and monitor CI
5. Iterate until all required checks pass (test ubuntu 3.13, pii-guard minimum)

### Phase 4: Update PR
1. Update PR body to reflect actual scope (cost aggregates only, no privacy)
2. Document what was dropped (archive profile, trend view, audit macro)
3. Document what remains for follow-up issues
4. Draft point-by-point response to Silmara for Vinícius to post

## Stacked PRs

**⚠️ CRITICAL:** PRs #106 and #109 are stacked on this branch
- Must NOT break them
- After merge + fixes, test that #106 and #109 still apply cleanly
- If they break, coordinate with their authors before pushing

## Risks

1. **Stacked PRs (#106, #109)**: Changes here may conflict with or break them
2. **Privacy code overlap**: Main already has privacy via #158, must not duplicate
3. **Incomplete events**: dbt build currently fails, needs robust handling
4. **Scope creep**: Original PR was too large, must stay focused on #45/#47
5. **Test coverage**: Removing features (archive, trend, audit) reduces coverage

## Success Criteria

- ✅ Merge commit on feat/45-47-cost-aggregates
- ✅ All Silmara blocker issues resolved (fixed or feature removed)
- ✅ All Silmara important issues addressed (fixed or documented)
- ✅ CI green: `test (ubuntu-latest, 3.13)` and `pii-guard` required
- ✅ PR #106 and #109 still apply cleanly
- ✅ PR body updated with real scope and drafted replies
- ✅ No duplicate privacy code from main
