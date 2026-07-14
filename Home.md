# Test Status Summary

## Scope

This update covers the complete current CTest inventory: 1,167 test cases.

## Results

| Result | Count |
| --- | ---: |
| Passed | 1,034 |
| Failed | 87 |
| Skipped | 46 |
| Total | 1,167 |

## Breakdown

| Test tier | Passed | Failed | Skipped | Total |
| --- | ---: | ---: | ---: | ---: |
| Regular kernel/filter/support tests | 1,019 | 0 | 46 | 1,065 |
| Static-review finding tests | 15 | 87 | 0 | 102 |
| Total | 1,034 | 87 | 46 | 1,167 |

The 46 skipped cases require unavailable AVX-512 CPU features.

The 87 failures are intentional finding-test contract failures. They have been consolidated into 49 GitHub issues, each with a self-contained analysis, source location, reproducer, expected behavior, observed behavior, impact, and validation criteria.

The former intermittent Limiter failure is resolved as a test-classification issue: the relevant SIMD helpers process full pitch and may modify output row padding. Such changes now emit an informational diagnostic, while active-pixel correctness and allocation-guard integrity remain mandatory failures.