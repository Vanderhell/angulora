# Performance

## ESP32-S3 observation (2026-12-08)

Measured on ESP32-S3 revision v0.2 at 240 MHz with ESP-IDF 5.5.1, Xtensa GCC 14.2.0 and `-O2`. Each case used 21 paired samples of 1,000 calls; the matching no-op batch was subtracted. Values are median cycles/call; they are observations for the listed fixed inputs, not worst-case bounds. Boundary cases are separately measured. The harness stores the scaled `cycles_x100` field; divide that raw field by 100 for cycles/call.

| Function | Representative | Boundary |
|---|---:|---:|
| `angulora_bearing2_q` | 2712.49 | 2530.49 |
| `angulora_cartesian_to_polar_q` | 3623.58 | 3786.93 |
| `angulora_cpx_to_polar_q` | 3842.96 | 3819.97 |
| `angulora_mod_phase_unwrap_i32` | 40.56 | 34.01 |
| `angulora_phase_to_tick_u32` | 38.00 | 34.01 |
| `angulora_q_hypot2` | 1131.05 | 1086.05 |
| `angulora_stepper_angle_from_steps_q` | 247.51 | 335.05 |
| `angulora_stepper_microstep_phase_u32` | 245.01 | 232.01 |

The harness reports 12,288 bytes configured main-task stack and 10,644 bytes minimum free in this run (1,644 observed bytes used); this is not a proven stack bound. The ESP-IDF validation map attributes 2,158 bytes of linked flash sections and 0 bytes of static RAM sections to the 8 linked Angulora production source objects. This is the source-object contribution in that validation image; it excludes runtime and test harness and is not a universal archive size. These measurements do not apply to other compilers, optimization levels or clock settings.
