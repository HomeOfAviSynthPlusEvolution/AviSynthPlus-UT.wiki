# Test Status Summary

## Scope

This update covers the complete current test inventory: 1,581 GoogleTest cases, executed on an AVX-512-capable AMD EPYC 9B14 host.

## Results

| Result | Count |
| --- | ---: |
| Passed | 1,487 |
| Failed | 94 |
| Skipped | 0 |
| Total | 1,581 |

## Breakdown

| Test tier | Passed | Failed | Skipped | Total |
| --- | ---: | ---: | ---: | ---: |
| Regular kernel/filter/support tests | 1,472 | 7 | 0 | 1,479 |
| Static-review finding tests | 15 | 87 | 0 | 102 |
| Total | 1,487 | 94 | 0 | 1,581 |

All supported AVX-512 variants executed on this host; no ISA-dependent tests were skipped.

The 87 failures are intentional finding-test contract failures. They have been consolidated into 49 GitHub issues, each with a self-contained analysis, source location, reproducer, expected behavior, observed behavior, impact, and validation criteria.

Limiter SIMD output-padding changes are reported as informational diagnostics because the tested helpers process full pitch. Active-pixel correctness and allocation-guard integrity remain mandatory checks.