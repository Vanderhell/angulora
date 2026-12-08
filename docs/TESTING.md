# Testing

## Build and run

The library test suite is registered with CTest. A strict Release build can be configured and run with:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DANGULORA_BUILD_TESTS=ON -DANGULORA_STRICT_WARNINGS=ON
cmake --build build --config Release --parallel
ctest --test-dir build --config Release --output-on-failure
```

Use a separate build directory for Debug builds. With a single-configuration generator, set CMAKE_BUILD_TYPE to Debug or Release at configure time. With a multi-configuration generator, select the configuration with --config for build and -C for CTest.

Test cases are maintained in the tests directory. Optional extended or compiler-specific test targets are controlled by the CMake options documented in the root CMakeLists.txt.

## Direct-call coverage and sanitizer validation ? 2026-12-08

- Direct API call scan: 8/8 public callable functions are called from test source compiled into a CTest-registered executable. This records direct call coverage; it is not branch or exhaustive correctness coverage.
- Sanitizers: MSYS2 Clang 22.1.7, Debug, `-fsanitize=address,undefined` ? configure, build and all registered CTest tests passed.
- Host matrix: GCC 16.1.0 and Clang 22.1.8 (Windows GNU target), Debug and Release; MSVC 19.42.34444.0, Debug and Release ? configure, build and CTest passed.

## ESP32-S3 validation (2026-12-08)

The dedicated ESP-IDF harness passed on ESP32-S3 revision v0.2 at 240 MHz: `ANGULORA_ALL9_PASS` (9/9 audit items; 8 callable functions and the public `angulora_cpx_q` type). The run used ESP-IDF 5.5.1, Xtensa GCC 14.2.0 and `-O2`. Each applicable numerical path exercised at least 100,000 deterministic seeded inputs and compared against independent mathematical references.

CORDIC measured errors for this run were: bearing2 maximum 6 Q0.32 codes (mean 1.2257, RMS 1.5837); Cartesian-to-polar maximum 6 codes (mean 1.2398, RMS 1.5973); complex-to-polar maximum 7 codes (mean 1.2248, RMS 1.6053). These are observed sample errors, not proven global bounds. The device firmware and complete per-input results are produced by `tests/esp32/`.

The harness CMake include path was corrected to point at the public `include` root so the current headers resolve in the firmware build. No production algorithm or public signature changed.
