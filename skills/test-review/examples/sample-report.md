# Sample test-review report

This is a real run of `test-review` on `skills/test-review/verify_results_test.py`, the test suite for `verify_results.py`. Both files come from David Brownell's code-review skill (MIT) and are used here unchanged, as recorded in UPSTREAM.md. I kept the report so you can see exactly what the skill hands back. The findings are real and apply to the upstream code, which this repository does not modify.

---

# Test Review Results

**Scope:** the whole test suite for `skills/test-review/verify_results.py` (no diff; review of the existing suite)  
**Diff command:** `git ls-files skills/test-review/verify_results.py skills/test-review/verify_results_test.py`  
**Test command:** `uv run --no-project --with typer --with pytest pytest skills/test-review/verify_results_test.py --durations=20 -rs`  
**Suite result:** 29 passed, 0 failed, 0 skipped in 0.09s (no coverage configured)  
**Items:** 17 across 4 batches

## Verification

```
OK: all 17 item(s) have exactly one well-formed result record.
  AQ-behavior: pass (severity high, population 29)
  AQ-distinct: pass (severity medium, population 29)
  AQ-sensitive: fail (severity high, population 5)
  AQ-specific: fail (severity medium, population 39)
  CV-edge: pass (severity high, population 5)
  CV-errors: fail (severity high, population 27)
  CV-lines: n/a (severity medium, population 0)
  CV-new: fail (severity high, population 5)
  MT-fixtures: fail (severity low, population 5)
  MT-isolation: pass (severity high, population 29)
  MT-names: pass (severity low, population 29)
  MT-private: pass (severity medium, population 29)
  MT-production: n/a (severity critical, population 0)
  R-deterministic: pass (severity high, population 1)
  R-pass: pass (severity critical, population 29)
  R-skip: n/a (severity medium, population 0)
  R-slow: pass (severity low, population 29)
```

## All Results

| ID | Category | Item | Severity | Population | Verdict | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| R-pass | Run Results | Ensure that every test in scope passes. | critical | 29 | pass | suite_output.txt reports 29 collected, 29 passed in 0.09s, no failures or errors. |
| R-skip | Run Results | Ensure that every skipped or expected-failure test states a reason, and that the reason is still valid. | medium | 0 | n/a | Ran with -rs; the suite output lists no skipped, xfail or disabled tests. |
| R-deterministic | Run Results | Ensure that tests are deterministic: no unseeded randomness, wall-clock time, live network, or dependence on test order. | high | 1 | pass | Read skills/test-review/verify_results_test.py in full. Every test writes to pytest's tmp_path or uses in-memory dicts. No random, time, datetime, sleep, socket or HTTP use. Re-running all 29 tests in reverse order passed (29 passed in 0.06s). |
| R-slow | Run Results | Ensure that no test is unexpectedly slow relative to the rest of the suite. | low | 29 | pass | The --durations=20 report shows all 20 slowest durations under 0.005s; the whole suite runs in 0.09s. |
| CV-new | Coverage | Ensure that each new or changed behavior has at least one test that exercises it. | high | 5 | fail | Public functions in skills/test-review/verify_results.py: LoadExpected, LoadResults, CheckRecord, Check, main. The first four are imported and tested. main, the command-line entry point, has no test. |
| CV-edge | Coverage | Ensure that boundary conditions are tested (None/null, empty, zero, negative, maximum values, off-by-one). | high | 5 | pass | Boundaries covered for the four tested functions: empty item list (line 112), empty results directory (180), zero population (221), negative population (261), boolean and string population (253, 267), whitespace-only text and evidence (153, 239), null evidence (245). main takes paths only; its missing-path cases are counted under CV-errors. |
| CV-errors | Coverage | Ensure that each error path is exercised by a test that asserts the expected failure. | high | 27 | fail | Enumerated 27 error paths in skills/test-review/verify_results.py: 12 SystemExit raises in LoadExpected, 4 in LoadResults, 4 in CheckRecord, 4 in Check, 3 in main. 19 have a test asserting the message. 8 have none. |
| CV-lines | Coverage | Ensure that changed production lines are executed by the tests. If no coverage data exists, verdict n/a with that reason. | medium | 0 | n/a | The repository has no coverage configured (no pyproject.toml, no pytest-cov setup), so the run produced no line coverage data. |
| AQ-behavior | Assertion Quality | Ensure that tests assert observable behavior, not only that mocks were called. | high | 29 | pass | Read all 29 tests in skills/test-review/verify_results_test.py. None uses mocks; every test asserts returned values, collected error strings, or the SystemExit message. |
| AQ-specific | Assertion Quality | Ensure that assertions are specific (exact values, entire strings) rather than truthiness or partial matches. | medium | 39 | fail | 39 assertions (assert statements plus pytest.raises). Most compare exact lists, dicts or full strings. Four check only a substring or use any(), so a changed message could still pass. |
| AQ-sensitive | Assertion Quality | Ensure that at least one test would fail if the production change were removed or inverted. | high | 5 | fail | For LoadExpected, LoadResults, CheckRecord and Check, inverting a check (for example removing the bool exclusion at line 159) makes a named test fail (test_CheckRecordRejectsBooleanPopulationSize). main has no test, so removing or breaking it would not fail the suite. |
| AQ-distinct | Assertion Quality | Ensure that each test covers distinct behavior and does not repeat the code path or assertion of another test. | medium | 29 | pass | Each test targets a different branch or input. The closest pair is test_LoadExpectedRejectsUnknownSeverity and test_LoadExpectedRejectsMissingSeverity, which share the branch at line 89 but test two different invalid inputs ('urgent' and None). |
| MT-production | Test Maintainability | Ensure that production code was not removed or weakened to make tests pass. | critical | 0 | n/a | Scope is a review of the existing suite against unchanged production code. No production file was changed. |
| MT-isolation | Test Maintainability | Ensure that tests do not share mutable state and pass when run individually or in any order. | high | 29 | pass | No module-level mutable state is written by tests. Each test gets its own tmp_path, and the expected fixture is function-scoped. The suite passed in reverse order. |
| MT-private | Test Maintainability | Ensure that tests exercise public behavior and do not test private members directly. | medium | 29 | pass | Tests import only the public names LoadExpected, LoadResults, CheckRecord, Check and Item. No underscore member of verify_results is used. |
| MT-fixtures | Test Maintainability | Ensure that repeated setup is extracted into fixtures or helpers. | low | 5 | fail | Shared helpers exist (_WriteItems, _OneItemList, _Record and the expected fixture), but five LoadExpected tests still build a near-identical one-batch, one-item list inline, varying only one field. |
| MT-names | Test Maintainability | Ensure that test names describe the behavior being verified. | low | 29 | pass | All 29 names state the function and the behavior, for example test_CheckRecordRejectsBooleanPopulationSize and test_LoadResultsCollectsParseErrorWithoutRaising. |

## Failures

### High

| ID | Category | Item | Detail | Evidence |
| --- | --- | --- | --- | --- |
| CV-new | Coverage | Ensure that each new or changed behavior has at least one test that exercises it. | skills/test-review/verify_results.py:213 main is never called by the suite. | Public functions in skills/test-review/verify_results.py: LoadExpected, LoadResults, CheckRecord, Check, main. The first four are imported and tested. main, the command-line entry point, has no test. |
| CV-errors | Coverage | Ensure that each error path is exercised by a test that asserts the expected failure. | skills/test-review/verify_results.py:60 batch not an object; skills/test-review/verify_results.py:67 batch with no id; skills/test-review/verify_results.py:73 batch with no items array; skills/test-review/verify_results.py:77 non-object item; skills/test-review/verify_results.py:84 item with no id; skills/test-review/verify_results.py:225 item list not found; skills/test-review/verify_results.py:229 results directory not found; skills/test-review/verify_results.py:242 exit 1 when problems are found. | Enumerated 27 error paths in skills/test-review/verify_results.py: 12 SystemExit raises in LoadExpected, 4 in LoadResults, 4 in CheckRecord, 4 in Check, 3 in main. 19 have a test asserting the message. 8 have none. |
| AQ-sensitive | Assertion Quality | Ensure that at least one test would fail if the production change were removed or inverted. | skills/test-review/verify_results.py:213 main is not covered by any test. | For LoadExpected, LoadResults, CheckRecord and Check, inverting a check (for example removing the bool exclusion at line 159) makes a named test fail (test_CheckRecordRejectsBooleanPopulationSize). main has no test, so removing or breaking it would not fail the suite. |

### Medium

| ID | Category | Item | Detail | Evidence |
| --- | --- | --- | --- | --- |
| AQ-specific | Assertion Quality | Ensure that assertions are specific (exact values, entire strings) rather than truthiness or partial matches. | skills/test-review/verify_results_test.py:185 substring 'no result files found'; skills/test-review/verify_results_test.py:229 any() over a partial string; skills/test-review/verify_results_test.py:236 substring of the verdict message; skills/test-review/verify_results_test.py:318 any() over a partial string. | 39 assertions (assert statements plus pytest.raises). Most compare exact lists, dicts or full strings. Four check only a substring or use any(), so a changed message could still pass. |

### Low

| ID | Category | Item | Detail | Evidence |
| --- | --- | --- | --- | --- |
| MT-fixtures | Test Maintainability | Ensure that repeated setup is extracted into fixtures or helpers. | skills/test-review/verify_results_test.py:94, skills/test-review/verify_results_test.py:118, skills/test-review/verify_results_test.py:128, skills/test-review/verify_results_test.py:144, skills/test-review/verify_results_test.py:154. | Shared helpers exist (_WriteItems, _OneItemList, _Record and the expected fixture), but five LoadExpected tests still build a near-identical one-batch, one-item list inline, varying only one field. |

## Unevaluated items

None. Three items are n/a with their reason in the evidence: R-skip (no skipped tests), CV-lines (no coverage configured) and MT-production (no production change in scope).
