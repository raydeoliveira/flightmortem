---
name: flightmortem
description: Inspect recorded ArduPilot .bin, PX4 .ulg or .ulog, and Betaflight/INAV .bbl flight logs. Estimate battery resistance and voltage sag, measure vibration spectra, review crash evidence and compare recordings with FlightMortem over MCP, Apify or the local CLI.
---

# flightmortem

Analyze saved drone flight logs without a live controller. The hosted tools run in an MCP client or browser. The local CLI requires a separate source checkout and Node.js 22.18.0 or later.

## Start with the hosted tools

Connect to `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` with [Streamable HTTP](https://github.com/raydeoliveira/flightmortem#connect-an-mcp-client) and call `tools/list` for the current arguments. Use `fm_inspect_log` to list channels in a recorded DataFlash, ULog or Blackbox file. Use `fm_power_health` when the log includes voltage and current or the caller has normalized `telemetry.battery`. Both calls are free and require no credentials.

For a free check, pass these arguments to `fm_power_health`. Expect `sample_count` of 4, `r_int_mohm` of 25 and `r_int_r2` of 1 in `result.structuredContent`.

```json
{"telemetry":{"battery":[
  {"t_s":0,"voltage_v":25,"current_a":0},
  {"t_s":1,"voltage_v":24.75,"current_a":10},
  {"t_s":2,"voltage_v":24.5,"current_a":20},
  {"t_s":3,"voltage_v":24.25,"current_a":30}
]}}
```

The [synthetic PX4 ULog file](https://github.com/raydeoliveira/flightmortem#inspect-a-px4-ulog-file) contains the same four readings over 3 seconds. It has no IMU samples. Use the [browser sample](https://www.raymonddeoliveira.com/software/flightmortem) or [Apify Actor](https://apify.com/raydeoliveira/flightmortem-mcp) to reproduce the 25 mΩ estimate.

For a user recording, send only data the user authorizes you to share. Pass a standard base64 file as `log_base64` or pass `telemetry` separately. The decoded file must fit within 1,572,864 bytes and the whole request within 2,097,152 bytes. Check JSON-RPC `error`, `result.isError` and any `warnings` before interpreting the result.

If `r_int_mohm` is null, report it as unavailable. The fit needs at least four paired voltage and current readings with enough variation and a negative voltage slope against discharge current.

Obtain approval before a metered call. On HTTP 402, report the tool and price from the [catalog](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json). The [comparison preview](https://github.com/raydeoliveira/flightmortem#compare-battery-sag-across-two-flights) shows how `fm_compare_flights` handles unavailable measurements. Keep credentials in client headers and out of tool arguments.

## CLI Discovery & Invocation

- Inspect machine-readable commands, flags, MCP tool pricing, and exit codes:
  `node src/adapters/cli.ts --describe`
- Pass `--json` for structured stdout `{ schema_version: 1, ok, command, data, error }`.
- Validate parameters and preview outputs without writing `--out` manifests or binding HTTP ports via `--dry-run`.
- Pass `--file <path>` for binary `.bin`, `.ulg`, `.ulog` or `.bbl` logs up to `52,428,800` bytes (`50 MiB`), `--input <json|->` for inline JSON, or `--baseline <path> --candidate <path>` for `compare`.

Subcommands (`8`):
- `inspect` (`fm_inspect_log`) reports sample counts, duration, sample rate, dropouts, events and parameters for binary logs or JSON telemetry for free.
- `power` (`fm_power_health`) — Free: Cell count from `cell_count`, `BAT_N_CELLS` or the highest pack voltage (`1S`–`12S`; `cell_source: "ambiguous"` with no per-cell figures when two counts fit), resting/min cell voltage, sag `%`, OLS `R_int` (`mOhm` + `R^2`), trapezoidal `mAh`/`Wh`, motor spread/saturation `%`.
- `fft` (`fm_fft_spectrum`) — Free: Cooley-Tukey Welch Hann PSD, MAD noise floor, parabolic sub-bin peak frequency, harmonic tagging, biquad notch & LPF targets.
- `diagnose` (`fm_crash_diagnose`) — Free: Rank 8 failure causes (motor saturation/loss, brownout, EKF divergence, high vibe/clipping, PID/D-term resonance, attitude loss, dropout, failsafe) + timeline in `< 20 KB` fingerprint; `CRASH_ROOT_CAUSED` / `CRASH_CAUSE_UNKNOWN` only with a sustained or attitude-corroborated impact above `42 m/s^2`.
- `tune` (`fm_tune_diff`) — Metered (`$0.015`): Bounds-clamped `<= 25%`-step PID/notch/LPF diff across `ardupilot`, `px4`, `betaflight`, `inav` with `apply_commands`, `rollback_commands`, and atomic `--out` manifest; only parameters with a known current value change (`safety_status: "NEEDS_CURRENT_VALUES"` otherwise).
- `compare` (`fm_compare_flights`) — Metered (`$0.010`): Before/after A/B regression delta across gyro noise dB, attitude RMS error, vibration, motor imbalance, and battery sag.
- `serve` — Start local Node HTTP `402` Streamable HTTP MCP server (`--host`, `--port 0..65535`).
- `mcp` — Run stdio JSON-RPC 2.0 MCP server (`2025-03-26`, billing bypassed locally).

## Streamable HTTP MCP (`2025-03-26`)

- **Hosted endpoint**: `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp`
- **Polar Pro Checkout (`$29` license)**: `https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?utm_source=github&utm_medium=listing&utm_campaign=flightmortem&utm_content=skill&utm_term=en`
- `GET`/`HEAD /health` — Health status, version, protocol version, tool count (`6`).
- `GET`/`HEAD /llms.txt` — Plain-text agent quickstart with free/metered tools, `claude mcp add`, and payment headers.
- `GET`/`HEAD /.well-known/mcp/server-card.json` (and `GET`/`HEAD /`) — Tool catalog, pricing tiers, `pricing`, `quickStart`, auth methods, and `polarCheckoutUrl`.
- `POST /mcp` — JSON-RPC 2.0 (`initialize`, `ping`, `tools/list`, `tools/call`; flat object schemas without `oneOf`/`anyOf`/`allOf` and read-only/idempotent MCP `annotations`; non-POST returns `405` + `Allow: POST, OPTIONS`; body limit `2,097,152` bytes; decoded `log_base64` limit `1,572,864` bytes; JSON-RPC batches of up to `64` messages, one response per request and none for notifications, with `initialize` and metered calls refused inside a batch; ids must be strings or integers).

Authentication for metered tools (`fm_tune_diff`, `fm_compare_flights`):
1. `PAYMENT-SIGNATURE` (or `X-PAYMENT` / `Authorization: Payment`) — x402 v2 verify + settle (`PAYMENT-RESPONSE` header on `200`; failed tool execution never settles payment).
2. `X-Polar-License-Key` — Polar.sh `/validate`: `status === "granted"`, `organization_id` = `POLAR_ORG_ID`, `benefit_id` = `POLAR_BENEFIT_ID`, not expired. Without `POLAR_BENEFIT_ID` every key is refused.
3. `Authorization: Bearer <token>` — Constant-time SHA-256 comparison against `API_KEYS_CSV`; a wrong token does not block a valid licence key or payment on the same call.

Missing or invalid credentials fail closed with HTTP `402`, `PAYMENT-REQUIRED`, and `WWW-Authenticate`.

## Apify Actor & Standby MCP

- **Actor mode** (`src/adapters/apify_main.ts`): Reads `INPUT` (`{ tool, arguments }` or `{ calls: [{ id?, tool, arguments }] }`), writes Dataset items and Key-Value Store `OUTPUT`, and charges `.actor/pay_per_event.json` events only for successful metered calls, each after its Dataset item is pushed; the run stops before exceeding `ACTOR_MAX_TOTAL_CHARGE_USD`. `chargeEvents: false` only skips the local charge log; on the Apify platform it is ignored.
- **Standby mode** (`APIFY_META_ORIGIN=STANDBY` or `FM_APIFY_MODE=standby`): Listens on `ACTOR_WEB_SERVER_PORT`/`PORT` (`4321` default, `"0"` preserved), answers `GET /` with `x-apify-container-server-readiness-probe` HTTP `200`, and serves `/mcp`.

## Exit Codes

`0` success | `1` runtime error | `2` usage / validation error (`ERR_INVALID_JSON`, `ERR_MISSING_FLAG_VALUE`) | `3` I/O, missing path (`ERR_FILE_NOT_FOUND`) or symlink error | `4` corrupt binary log format | `5` payload limit or permission error (`ERR_PERMISSION_DENIED`) | `130` `SIGINT`/`SIGTERM`
