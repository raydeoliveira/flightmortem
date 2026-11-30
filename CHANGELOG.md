# Changelog

All notable changes to `flightmortem` are documented in this file.

## [0.2.0] - 2026-11-30

Corrections from an adversarial QA review of `0.1.2`, deployed live to `https://flightmortem-mcp.raymond-deoliveira.workers.dev` with `POLAR_BENEFIT_ID` enforcement and shared Cloudflare Secrets Store bindings (`API_KEYS_CSV`, `X402_PAY_TO_ADDRESS`, `X402_FACILITATOR_URL`). Checked with the unit, Secrets Store, and end-to-end suites, hand-written golden vectors, and `49` mutants; not run against logs recorded by flight-controller firmware or physical hardware.

### Changed (breaking)
- Licence keys need the new `POLAR_BENEFIT_ID` setting. A key unlocks metered tools only when Polar reports `status: "granted"`, an `organization_id` equal to `POLAR_ORG_ID`, a `benefit_id` equal to `POLAR_BENEFIT_ID`, and no past `expires_at`; without `POLAR_BENEFIT_ID` every key is refused. `0.1.2` checked only the status and expiry.
- `fm_power_health` no longer accepts `motor_min_norm` / `motor_max_norm`, and `fm_crash_diagnose` no longer accepts `crash_window_s`. `0.1.2` listed them in the tool schemas but never read them; they now fail with `ERR_UNKNOWN_FIELD`.
- `chargeEvents` is removed from `.actor/input_schema.json`. On the Apify platform (`APIFY_IS_AT_HOME`) it no longer turns pay-per-event charging off; in local runs `chargeEvents: false` still skips the local charge log.
- A JSON-RPC `id` must be a string or an integer: `"id": null` or a fractional id is `-32600` Invalid Request (MCP `2025-03-26` does not allow a null id; `0.1.2` answered it).
- New output values: `fm_crash_diagnose` `verdict` `CRASH_CAUSE_UNKNOWN` and `power_snapshot.cell_source`; `fm_power_health` `cell_source` `"ambiguous"` (with `cell_count` and `min_cell_v` `null`); `fm_fft_spectrum` peak `tone_amplitude`, and `null` LPF targets when no peak is identified; `fm_tune_diff` `safety_status` `NEEDS_CURRENT_VALUES`.

### Added
- JSON-RPC 2.0 batches on the Worker, the Node HTTP server, Apify Standby and the stdio server: `1`–`64` messages, one response per request in request order, none for notifications (HTTP `202` when only notifications arrive), `-32600` for an empty or oversized batch. `initialize` and metered `tools/call` are refused inside a batch, so one payment or pay-per-event charge covers exactly one call. `0.1.2` answered every batch with a single `-32600` error.
- CLI error codes: `ERR_INVALID_JSON` (exit `2`) for a JSON file that does not parse, `ERR_FILE_NOT_FOUND` (exit `3`) for a missing `--file`, `--input`, `--baseline`, `--candidate` path or `--out` directory, and `ERR_PERMISSION_DENIED` (exit `5`). `0.1.2` returned `ERR_RUNTIME` with exit `1` for invalid JSON. A flag followed by another flag (`--file --json`) is `ERR_MISSING_FLAG_VALUE` (exit `2`) in one JSON document (`0.1.2` took `--json` as the path and printed only a plain-text error); `--file=<value>` passes a value that starts with `--`.

### Fixed
- Billing gate: a wrong Bearer token or a rejected licence key no longer ends the check, so a valid licence key or x402 payment on the same call still counts; a call with no valid credential still gets HTTP `402`. A rejected key is cached for `60 s`. Polar and x402 facilitator messages are logged to stderr as reason codes and no longer returned to the caller.
- Anonymous free calls no longer write one KV key each; paid calls are still metered.
- Apify Actor: each Dataset item is pushed before its charge and nothing is charged when the push fails; a batch run stops before exceeding `ACTOR_MAX_TOTAL_CHARGE_USD` (`ERR_SPENDING_LIMIT`) and after a rejected charge; charges go to the run in `ACTOR_RUN_ID` (the variable Apify documents), with `APIFY_ACTOR_RUN_ID` as a fallback. Standby charge errors no longer echo the exception text.
- PX4 ULog: a self-referential format is rejected with `ERR_CORRUPT_ULOG` in under `50 ms` of CPU (measured: `0.7`–`3.1 ms`; `0.1.2` spent `2.7 s` of CPU on the same `48`-byte file and returned no error); formats nested deeper than `16` or larger than `65,535` bytes are skipped with a warning. A zero block or corrupt record no longer ends the parse silently: the reader resynchronises and reports byte offsets. `actuator_outputs` are normalised with `PWM_MAIN_MINn` / `PWM_MAIN_MAXn` from the log; without them `1000`–`2000 us` is assumed and a warning says so.
- ArduPilot `.bin`: IMU `GH`/`AH` are read as health flags, not clip counts; clipping comes from the cumulative `VIBE` counters, counted from take-off. Motors are ordered by `SERVOn_FUNCTION` `33`–`40` (Motor1–8) over RCOU channels `1`–`14`, with a warning when the fallback (outputs `1`–`8` that carry PWM) is used. Only instance `0` enters each series (`BAT` `Inst` is now read), so battery instances no longer mix. `ERR` events name the subsystem, and `ECode 0` is `ERROR_RESOLVED` (except subsystem `24`, EKF primary changed) instead of an error.
- Betaflight/INAV `.bbl`: the decoder is rewritten from the published Blackbox format description ("Blackbox Internals", data version `2`): `I`/`P` frames with predictors `0`–`6`, `8`, `9` and encodings `0`, `1`, `3`–`9`, history reset at every `I` frame, `S`/`G`/`H` frames framed, `LOG_END` recognised. Gyro samples are `gyroADC x gyro_scale` read as deg/s and converted to rad/s (`0.1.2` reported deg/s as rad/s); a missing `gyro_scale` omits the IMU stream, and a `motorOutput` header that differs from `minthrottle..maxthrottle` omits motor outputs, each with a warning. The firmware comes from `Firmware revision` (`0.1.2` read a `Firmware` header and reported INAV logs as Betaflight). Event types other than `LOG_END` are skipped to the next `I` frame and named in a warning (`0.1.2` read type `14` as a disarm). An undecodable frame resynchronises at the next confirmed `I` frame and the skipped bytes are counted; a truncated final frame is dropped alone (`0.1.2` threw `ERR_CORRUPT_BBL`), which is now raised only when no main frame decodes. A predictor, encoding or data version outside the description stops the session with `unsupported predictor N` / `unsupported encoding N` (`0.1.2` decoded predictor `11` silently). Assumptions the description does not state are listed in `warnings`.
- `fm_tune_diff` proposes a change only for a parameter whose current value the log or `current_params` gives, and skips disabled, out-of-range and non-positive values with a warning; `0.1.2` started from a built-in default. Safety bounds apply before the `max_step_pct` clamp, and rounding moves toward the current value, so the step limit holds after rounding. INAV gets INAV setting names (`gyro_main_lpf_hz`, `mc_d_roll`, ...) instead of Betaflight's.
- `fm_crash_diagnose`: a `CRASH_*` verdict needs an accelerometer cluster above `42 m/s^2` that is sustained (`>= 3` samples over `>= 10 ms`) or corroborated by more than `30 deg` of attitude tracking error from `0.5 s` before to `2 s` after it. Disarm, failsafe and error events, a lone `4.6 g` sample and a well-tracked `80 deg` roll are no longer crashes. Attitude error is actual minus desired, only where a setpoint exists. The summary starts with the verdict.
- `fm_power_health`: the cell count is inferred from the highest pack voltage at `3.65`–`4.35 V` per cell over `1S`–`12S`, so `5S` and `7S` packs are recognised; when two counts fit, `cell_source` is `"ambiguous"`, a warning names both, and no brown-out verdict is drawn. Resting voltage is the median of the samples under `5 A` when there is at least one (`0.1.2` needed two).
- `fm_fft_spectrum`: spectra use the logged timestamps (jitter over `1 %` of the median interval is resampled with a warning) instead of the declared rate or sample index, and the oscillation rule uses `tone_amplitude` (`>= 0.03 rad/s`), so its verdict no longer changes with the sample rate between `250 Hz` and `8 kHz`.
- Every tool completes on `130,000`-sample inputs; `0.1.2` spread arrays into `Math.max`/`Math.min` and threw `RangeError`.

### Tests
- `11` new test files (`62` tests) with hand-computed expected values: billing negatives, Apify charging, ULog hardening, `130,000`-sample inputs, tune baselines, crash verdicts, ArduPilot field semantics, spectrum scaling, Blackbox decoding, cell counts and motor balance, and CLI/JSON-RPC edges.
- Existing expectations corrected to the specifications: the Polar stub in `tests/cli_and_mcp.test.ts` now returns `organization_id` and `benefit_id` as Polar's validate response does; `tests/forensics_and_tune.test.ts` gives INAV its own setting names; the Blackbox fixture (`tests/fixtures.ts`) and `tests/parsers.test.ts` use the headers, `LOG_END` event and firmware string the format description defines, and expect no events from an undefined event type.

## [0.1.2] - 2026-11-24

### Added
- Exposed `GET`/`HEAD /llms.txt` and enriched `/.well-known/mcp/server-card.json` (`llmsTxt`, `documentationUrl`, structured `pricing`, `quickStart`) for self-discovering AI clients.

### Changed
- Promoted `fm_crash_diagnose` (`flightmortem diagnose`) from `$0.020` metered to Free (`$0`, zero auth, zero Apify PPE charge) so pilots and agents get full 8-cause crash forensics free alongside `fm_inspect_log`, `fm_power_health`, and `fm_fft_spectrum` (`4` free / `2` metered tools: `fm_tune_diff`, `fm_compare_flights`).

## [0.1.1] - 2026-11-24

### Changed
- Promoted `fm_fft_spectrum` (`flightmortem fft`) from `$0.010` metered to Free (`$0`, zero auth, zero Apify PPE charge) so pilots and agents get full log inspection, battery `R_int`, and Welch Hann gyro/accel FFT + notch targets out of the box (`3` free / `3` metered tools).
- Added 1-command Claude Code setup, live HTTPS `curl` quickstarts, and verified test results on real upstream `PX4/pyulog`, `ArduPilot/pymavlink`, and `blackbox-log` firmware logs plus live Apify run `pWULcpXsFKlwwIJoz`.

## [0.1.0] - 2026-11-24

### Added
- Clean zero-dependency TypeScript implementation across `32` source modules (`5,290` lines, `237,180` bytes) targeting Node `>= 22.18.0`, Cloudflare Workers (`23`-module closure with `0` `node:*` imports), and `node:22-alpine` Apify containers.
- Native binary parsers for ArduPilot DataFlash `.bin` (`0xA3 0x95` + `FMT` schemas), PX4 ULog v1 `.ulog`, Betaflight/INAV `.bbl` Blackbox (single and multi-session `--log-index`), and normalized JSON telemetry.
- Cooley-Tukey Radix-2 Welch Hann-windowed gyro/accel PSD (`fm_fft_spectrum`) with parabolic sub-bin peaks, MAD noise floor, harmonic detection, and notch/LPF targets.
- Battery OLS `R_int` (`mOhm` + `R^2`), auto `1S`–`12S` cell detection, trapezoidal `mAh`/`Wh`, hover throttle, and motor imbalance/saturation analyzer (`fm_power_health`).
- 8-cause crash forensics engine (`fm_crash_diagnose`) producing `< 20 KB` timelines and root-cause fingerprints.
- Bounds-clamped `<= 25%`-step PID/notch/LPF tune diff synthesizer (`fm_tune_diff`) across ArduPilot, PX4, Betaflight, and INAV with apply/rollback scripts and atomic `--out` manifest output.
- A/B regression flight comparator (`fm_compare_flights`), CLI (`inspect`, `power`, `fft`, `diagnose`, `tune`, `compare`, `serve`, `mcp`), MCP `2025-03-26` HTTP `402` server, and Apify Actor / Standby adapter.
- Unit, integration, adversarial QA, E2E subprocess suites (`20` unit + `2` E2E tests), and independent Python `struct.pack` + Welch DFT + OLS oracle verification.
