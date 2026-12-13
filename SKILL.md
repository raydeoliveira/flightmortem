---
name: flightmortem
description: >-
  Inspect recorded ArduPilot DataFlash, PX4 ULog (.ulg or .ulog) and
  Betaflight Blackbox logs over hosted MCP. Use when an agent needs sample
  counts, battery resistance or vibration measurements from recordings.
---

# FlightMortem

## Start with the hosted tools

- **Hosted endpoint**: `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` (`claude mcp add --transport http flightmortem https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp`)
- **Live Browser Sample**: `https://www.raymonddeoliveira.com/software#flightmortem-example`
- **Apify Actor**: `https://apify.com/raydeoliveira/flightmortem-mcp`

Connect to `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` and call `tools/list` for the current arguments and pricing:
- **Free (no auth)**: `fm_inspect_log` (parse `.bin`/`.ulog`/`.bbl`/JSON channels & sample rates), `fm_power_health` (cell count, sag %, OLS battery `R_int` in `mOhm`), `fm_fft_spectrum` (Welch Hann gyro/accel PSD & notch targets), `fm_crash_diagnose` (8-cause root-cause ranking).
- **Metered (`$0.01–$0.015` x402 v2 or `$29` Polar Pro `X-Polar-License-Key`)**: `fm_tune_diff` (`$0.015`, `<=25%`-step PID/notch diff), `fm_compare_flights` (`$0.010`, before/after regression delta).

Start with the [synthetic PX4 ULog fixture](https://github.com/raydeoliveira/flightmortem#inspect-a-px4-ulog-file). Its four readings cover 3 seconds. The hosted parser returned `px4_ulog` with 4 battery samples, and the battery analysis returned `r_int_mohm: 25`. A hosted request sends its supplied bytes to FlightMortem. Use the fixture or choose a log you can share.

## Input formats

| Input | How to send it |
|---|---|
| ArduPilot DataFlash `.bin`, PX4 ULog v1 `.ulg` or `.ulog`, Betaflight Blackbox `.bbl` | Pass standard base64 in `log_base64`. The decoder reads format markers in the file bytes. |
| Normalized telemetry | Pass a `telemetry` object. For battery analysis use `telemetry.battery`, with `t_s`, `voltage_v` and `current_a` in each row. |

Supply one input form per request. The hosted binary limit is 1,572,864 decoded bytes. A successful tool call returns its measurements in `result.structuredContent`. Check `isError` and `warnings` before interpreting a result.

See the [Quick Start](https://github.com/raydeoliveira/flightmortem#quick-start) for the browser and Apify samples. Read the [hosted tool catalog](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) for prices before using metered tools.
