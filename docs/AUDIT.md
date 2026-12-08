# Technical audit

## Scope and result

The public API contains eight callable C99 functions and one public value type.
All eight functions are directly called by the enabled host test suite. Public
declarations, production definitions, and the CMake source list are consistent.

The polar-conversion tests use an independent integer square-root reference.
An earlier floating-point oracle misclassified the exact norm for
`(-460847552, 1817114720)` near a half-integer boundary. The reference now uses
binary search and exact remainder comparison; the regression case remains in
the test suite. No production algorithm change was required.

| Classification | Finding | Resolution |
|---|---|---|
| TEST FIX | The long-double radius oracle could round to the wrong side of an exact half-integer on MSVC. | Replaced the oracle with independent integer arithmetic and added the boundary regression. |
| TEST FIX | The Cartesian/complex polar differential test was not registered with CTest. | Registered `test_to_polar` alongside `test_audit`. |
| BUILD FIX | Strict Clang rejected source files without final newlines. | Added final newlines; strict GCC, Clang, MSVC, and ClangCL builds pass in the recorded matrix. |
| OK | Fixed-point scaling, phase modulo arithmetic, signed boundaries, output preservation, and invalid parameter handling match the tested contracts. | Existing direct and deterministic differential tests remain enabled. |
| RISK | CORDIC phase outputs are approximate. | Error statistics are measured samples, not a proven global bound. |
| RISK | Historical ESP32-S3 evidence exists for this library. | Current source revision: **HW NOT VERIFIED**. |

## Direct API register

| Public entry | Direct test | Status |
|---|---|---|
| `angulora_bearing2_q` | `test_audit` | Covered |
| `angulora_cartesian_to_polar_q` | `test_audit`, `test_to_polar` | Covered |
| `angulora_cpx_q` value type | `test_audit`, public-header smoke | Covered |
| `angulora_cpx_to_polar_q` | `test_audit`, `test_to_polar` | Covered |
| `angulora_mod_phase_unwrap_i32` | `test_audit` | Covered |
| `angulora_phase_to_tick_u32` | `test_audit` | Covered |
| `angulora_q_hypot2` | `test_audit` | Covered |
| `angulora_stepper_angle_from_steps_q` | `test_audit` | Covered |
| `angulora_stepper_microstep_phase_u32` | `test_audit` | Covered |

Host compiler and CTest evidence is in [Testing](TESTING.md). Numerical error
measurements and historical hardware data are in [Performance](PERFORMANCE.md).
