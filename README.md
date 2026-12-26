# FlightMortem

FlightMortem analyzes recorded drone flight logs from ArduPilot DataFlash, PX4 ULog and Betaflight Blackbox in your browser or MCP client. Inspect the channels, estimate battery resistance or measure vibration without connecting a flight controller.

[Compare battery readings in your browser](https://raydeoliveira.github.io/flightmortem/) or [download the offline page](https://github.com/raydeoliveira/flightmortem/releases/download/v0.2.0/FlightMortem-Battery.html). The free comparison opens spreadsheets saved as CSV or TSV and FlightMortem JSON. The readings stay on your device. Similar voltage drops alone cannot establish whether a battery is safe to fly.

[估算无人机电池内阻](docs/start.md#zh-cn) · [Estimar la resistencia interna de la batería](docs/start.md#es) · [Estimar a resistência interna da bateria](docs/start.md#pt-br) · [Estimer la résistance interne de la batterie](docs/start.md#fr) · [تقدير المقاومة الداخلية للبطارية](docs/start.md#ar)

[![raydeoliveira/flightmortem MCP server](https://glama.ai/mcp/servers/raydeoliveira/flightmortem/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/flightmortem)

## Quick Start

[Run the free battery sample](https://www.raymonddeoliveira.com/software/flightmortem) without uploading a flight log. In four synthetic readings, the pack drops from 25 V to 24.25 V as current rises from 0 to 30 A. That's **3% voltage sag** and an estimated **25 mΩ** of pack resistance.

[Use a spreadsheet](#use-a-spreadsheet) · [Inspect a PX4 sample](#inspect-a-px4-ulog-file) · [Connect an MCP client](#connect-an-mcp-client) · [Preview a flight comparison](#compare-battery-sag-across-two-flights)

To reproduce the result with curl, send the four readings to the hosted service. No account or API key is needed.

```bash
curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {"name": "fm_power_health", "arguments": {"telemetry": {"battery": [
    {"t_s": 0, "voltage_v": 25.0,  "current_a": 0},
    {"t_s": 1, "voltage_v": 24.75, "current_a": 10},
    {"t_s": 2, "voltage_v": 24.5,  "current_a": 20},
    {"t_s": 3, "voltage_v": 24.25, "current_a": 30}
  ]}}}
}
JSON
```

Look for `r_int_mohm: 25`, `sag_pct: 3` and `sample_count: 4` under `result.structuredContent`. The fitted slope is −0.025 V per ampere. FlightMortem reports its magnitude in milliohms.

## Use a spreadsheet

Paste three columns from a spreadsheet into the [offline battery converter](docs/battery.html). It accepts decimal commas and leaves your flight log on your computer.

1. On GitHub, choose **Download raw file** and open `battery.html` in your browser. Select **Try four readings** to see the voltage plot.
2. To use your own data, clear the sample and paste at least four rows in this order — elapsed seconds, pack voltage in volts and discharge current in amps. Use increasing times and positive current for discharge. A reading at zero current is valid.
3. Review the JSON and save it as `battery.json` in an empty folder. Only the optional curl command on the page sends those readings to the free `fm_power_health` service. The page includes commands for Windows PowerShell, macOS and Linux.

Spreadsheet tabs and semicolons both work with decimal commas. For comma-separated CSV, use decimal points. Leave out headings, extra columns and thousands separators. These synthetic rows give the same **25 mΩ** and **3% sag** as the example above.

```text
0;25,00;0
1;24,75;10
2;24,50;20
3;24,25;30
```

## Inspect a PX4 ULog file

[Download the synthetic PX4 sample](https://raw.githubusercontent.com/raydeoliveira/flightmortem/main/examples/px4-battery.ulg) and save it as `px4-battery.ulg` in your working directory. It contains four battery readings.

```bash
log_base64=$(base64 < px4-battery.ulg | tr -d '\r\n')
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"fm_inspect_log","arguments":{"log_base64":"%s"}}}\n' "$log_base64" |
  curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
    -H 'Content-Type: application/json' --data-binary @-
```

The hosted parser returned `format: "px4_ulog"`, `duration_s: 3`, `sample_counts.battery: 4` and an empty `warnings` list. Change `fm_inspect_log` to `fm_power_health` to recover `r_int_mohm: 25` from this 255-byte file. It has no IMU samples, so it can't support a vibration spectrum.

### Inspect your own log

The hosted endpoint receives the file bytes. Use a log you can share and keep the entire JSON request under 2 MiB, including the base64 text. Replace `px4-battery.ulg` with the quoted path to an ArduPilot DataFlash `.bin`, a PX4 ULog v1 `.ulg` or `.ulog`, or a Betaflight Blackbox `.bbl`. The decoder detects the format from the bytes.

**If `r_int_mohm` is null**, check the recorded channels. Resistance estimation needs at least four readings that pair pack voltage with current. The readings must vary enough to fit a line, and the fitted voltage must fall as discharge current rises. You can also send the pairs as `telemetry.battery` using the curl example above.

## Compare battery sag across two flights

[Open the flight comparison](https://www.raymonddeoliveira.com/software#example=fm-compare-flights) to see both sample packs. **Copy example link** shares the built-in example without your telemetry. Opening the link costs nothing.

The [two synthetic recordings](examples/battery-comparison.json) use identical current steps. The second pack falls to 24.70 V at 30 A. The local `fm_compare_flights` calculation returned `IMPROVED` for the one metric these readings support.

| Metric | Baseline | Candidate | Change |
|---|---:|---:|---:|
| Voltage sag | 3.0% | 1.2% | −1.8 percentage points |

The relative change is −60% (`sag_delta_pct: -60`). Four other metrics are unavailable because the example contains only battery data.

For one pack, `fm_power_health` is free. To compare both recordings automatically, pass the [example JSON](examples/battery-comparison.json) as the arguments to `fm_compare_flights`. The hosted comparison costs `$0.01` via x402 or accepts a [$29 Pro key](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?utm_source=github&utm_medium=listing&utm_campaign=flightmortem&utm_content=readme&utm_term=en).

## Connect an MCP client

Choose one setup. The free tools use Streamable HTTP without credentials.

**Codex**

```bash
codex mcp add flightmortem --url https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp
```

**Claude Code**

```bash
claude mcp add --transport http flightmortem https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp
```

**Clients with an HTTP `mcpServers` configuration** can merge the `flightmortem` entry into their existing settings.

```json
{"mcpServers":{"flightmortem":{"url":"https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp"}}}
```

> Use only fm_power_health. At seconds 0 through 3, voltage is 25, 24.75, 24.5 and 24.25 V. The currents are 0, 10, 20 and 30 A. What are the pack resistance and voltage sag?

Expect **25 mΩ** and **3% sag**. If you see HTTP 402, check the tool name. The power check is free. A Pro key belongs in the client's secret settings for the `X-Polar-License-Key` header. Keep it out of prompts and shared JSON.

To disconnect, run `codex mcp remove flightmortem` or `claude mcp remove flightmortem`, or remove the JSON entry. See the [agent reference](SKILL.md) and [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fflightmortem/versions/latest).

[Try FlightMortem on Apify](https://apify.com/raydeoliveira/flightmortem-mcp) for the same prefilled sample. Its single dataset row gives `data.r_int_mohm` of `25` and `data.sample_count` of `4`. The sample uses zero paid Actor events.

## What It Does / What It Does Not Do

| Surface / Tool | Tier / Price | What It Does |
|---|---|---|
| `fm_inspect_log` / `flightmortem inspect` | Free (`$0`) | Parses ArduPilot DataFlash `.bin`, PX4 ULog v1 `.ulg` or `.ulog`, Betaflight/INAV `.bbl` (multi-session `--log-index`), or JSON telemetry into sample counts, duration, sample rate, dropouts, events, and parameters |
| `fm_power_health` / `flightmortem power` | Free (`$0`) | Battery cell count from `cell_count`, `BAT_N_CELLS`, or the highest pack voltage (`1S`–`12S` at `3.65`–`4.35 V` per cell; `cell_source: "ambiguous"` and no per-cell figures when two counts fit), resting voltage (median of samples under `5 A`) vs minimum, sag `%`, OLS internal resistance `R_int` (`mOhm` + `R^2`), trapezoidal `mAh`/`Wh`, hover throttle, motor spread `%`, and saturation `%` |
| `fm_fft_spectrum` / `flightmortem fft` | Free (`$0`) | Cooley-Tukey Radix-2 Welch Hann-windowed PSD (detrended 50%-overlap segments) on the logged timestamps, MAD noise floor, parabolic sub-bin peaks with `tone_amplitude`, `2x`/`3x`/`4x` harmonic tagging, and biquad notch / gyro LPF / D-term LPF targets (`null` when no peak is identified) |
| `fm_crash_diagnose` / `flightmortem diagnose` | Free (`$0`) | Ranks 8 failure causes (motor saturation/loss, battery brownout sag, EKF innovation divergence, high vibration/clipping, PID/D-term resonance oscillation, attitude tracking loss, logging dropout, failsafe/error events) + chronological timeline in a `< 20 KB` fingerprint; a `CRASH_*` verdict needs a sustained or attitude-corroborated impact above `42 m/s^2` (`CRASH_CAUSE_UNKNOWN` when no cause rule fired) |
| `fm_tune_diff` / `flightmortem tune` | Metered (`$0.015`) | Synthesizes ArduPilot, PX4, Betaflight, and INAV PID/notch/LPF adjustments clamped to parameter safety bounds and then to `max_step_pct <= 25%`, only for parameters whose current value the log or `current_params` gives (otherwise `safety_status: "NEEDS_CURRENT_VALUES"`), emitting `apply_commands`, `rollback_commands`, and atomic `--out` rollback manifests |
| `fm_compare_flights` / `flightmortem compare` | Metered (`$0.010`) | A/B before/after comparison returning `IMPROVED`/`REGRESSED`/`MIXED`/`UNCHANGED` across gyro noise floor dB, attitude RMS error, vibration RMS, motor imbalance, and battery sag |
| HTTP `402` & stdio MCP | MCP `2025-03-26` | Hosted Streamable HTTP MCP at `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` and local `flightmortem mcp` stdio server; both take JSON-RPC batches of up to `64` messages (metered calls and `initialize` must be sent on their own) |
| Apify Actor & Standby MCP | PPE / Standby | Single (`{ tool, arguments }`) and batch (`{ calls }`) Dataset/`OUTPUT` runner plus HTTP Standby `/mcp` server |

**What It Does Not Do**:
- Does not connect to live flight controllers over USB, MAVLink serial, or MSP radios (`flightmortem` operates offline on recorded logs and telemetry JSON).
- Does not synthesize or flash full parameter dumps; parameter changes are emitted as clamped `<= 25%`-step diffs with explicit rollback commands requiring pilot review.
- Inline MCP `log_base64` inputs are capped at `1,572,864` decoded bytes inside a `2,097,152`-byte JSON-RPC body (use local CLI `--file` for larger logs up to `52,428,800` bytes).
- PX4 ULog nested struct decoding reads the standard topics (`sensor_combined`, `vehicle_angular_velocity`, `vehicle_attitude`, `vehicle_attitude_setpoint`, `actuator_outputs`, `actuator_motors`, `battery_status`, `estimator_status`, `vehicle_status`); vendor-proprietary encrypted logs are rejected fail-closed.
- Betaflight/INAV Blackbox decoding covers what the published Blackbox format description ("Blackbox Internals", data version `2`) defines: `I`/`P` main frames with predictors `0`–`6`, `8`, `9` and encodings `0`, `1`, `3`–`9`; `S`, `G` and `H` frames are read for framing only; of the `E` events only `LOG_END` is defined, so other event types are skipped to the next `I` frame and never given a meaning. A predictor, encoding or data version outside the description stops the session with `unsupported predictor N` / `unsupported encoding N` in `warnings`; units and roundings the description does not state (gyro `deg/s` per count, `0.01 V`/`0.01 A` battery fields, `AVERAGE_2` rounding toward zero) are named in `warnings`.
- The Blackbox path was verified only against the description's text (read as a web page; no decoder source was copied) and golden vectors written by hand from it (`tests/blackbox.ts`, `tests/blackbox_decoder.test.ts`), including the description's own variable-byte and `TAG8_4S16` examples. It has not been run against logs recorded by Betaflight or INAV firmware.

## Install & Uninstall

Use the hosted endpoint with curl or an MCP client. The public GitHub repository contains documentation and MCP metadata. The local CLI and tests require a separate source checkout.

The source checkout requires Node.js `>= 22.18.0` with zero runtime or dev npm dependencies. The TypeScript files in `src/` total 328,535 bytes.

```bash
node --test --test-concurrency=2 tests/*.test.ts e2e/*.test.ts
```

On Apple Silicon macOS with Node.js `v25.9.0`, all 102 tests passed across 27 suites. The HTTP tests need permission to listen on local ports.

Earlier release checks for `0.2.0` included the following.

- The mutation check covered 49 hand-written mutants of the parsers, analysis rules, billing gate and CLI/MCP edges. Each failed at least one test. The `0.1.2` suites caught 3 of the 28 mutants in the QA review's list.
- Not repeated for `0.2.0`: the `0.1.x` checks against an independent Python oracle and against sample logs from `PX4/pyulog`, `ArduPilot/pymavlink` and `blackbox-log/blackbox-log`. No log files were downloaded for this release, and its Blackbox decoder is new.
- On 2026-12-07, the hosted Cloudflare Worker reported `0.2.0` at `/health` and in its MCP `initialize` reply. The Official MCP Registry entry listed `0.2.0`.

To uninstall locally, remove the `flightmortem` directory.

## CLI and MCP examples

### 1. Local CLI (source checkout)

Inspect capability schema and exit codes:

```bash
node src/adapters/cli.ts --describe
```

To run the PX4 example locally, use `node src/adapters/cli.ts power --file examples/px4-battery.ulg --json`. The result includes `"sample_count":4`, `"r_int_mohm":25` and `"r_int_r2":1`.

You can also estimate battery resistance and voltage sag from inline JSON.

```bash
node src/adapters/cli.ts power --input '{"telemetry":{"battery":[{"t_s":0,"voltage_v":25.0,"current_a":0},{"t_s":1,"voltage_v":24.4,"current_a":24},{"t_s":2,"voltage_v":23.8,"current_a":48},{"t_s":3,"voltage_v":24.4,"current_a":24}]}}' --json
```

Observed output:

```json
{"schema_version":1,"ok":true,"command":"power","data":{"firmware":"json","sample_count":4,"motor_sample_count":0,"cell_count":6,"cell_source":"auto_inferred","resting_voltage_v":25,"min_voltage_v":23.8,"max_sag_v":1.2,"sag_pct":4.8,"min_cell_v":3.9667,"r_int_mohm":25,"r_int_r2":1,"consumed_mah":23.33,"consumed_wh":0.564,"peak_current_a":48,"mean_current_a":24,"hover_throttle_norm":null,"motor_count":0,"motor_means":[],"motor_imbalance_pct":null,"motor_saturation_pct":null,"warnings":[]}}
```

The resting voltage is the median of the samples drawn under `5 A` (here the single `0 A` reading, `25.0 V`); `25.0 V` fits only `6S` (`4.17 V` per cell), so the count is inferred.

Common workflows on recorded binary logs:

```bash
node src/adapters/cli.ts inspect --file flight.bin --json
node src/adapters/cli.ts fft --file flight.bin --sensor gyro --window-size 512 --json
node src/adapters/cli.ts diagnose --file crash.ulog --cell-count 6 --json
node src/adapters/cli.ts tune --file noisy.bbl --log-index 0 --max-step-pct 15 --out tune_manifest.json --dry-run --json
node src/adapters/cli.ts compare --baseline before.bin --candidate after.bin --json
```

### 2. HTTP `402` Streamable HTTP MCP & Stdio MCP

From a source checkout, dry-run or run the local MCP server:

```bash
node src/adapters/cli.ts serve --dry-run --json
API_KEYS_CSV="demo-key" node src/adapters/cli.ts serve --host 127.0.0.1 --port 8787
node src/adapters/cli.ts mcp
```

For the hosted server, see [Connect an MCP client](#connect-an-mcp-client). Its [tool catalog](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) lists prices and authentication methods.

- Free tools (`fm_inspect_log`, `fm_power_health`, `fm_fft_spectrum`, `fm_crash_diagnose`) work without credentials.
- Metered tools (`fm_tune_diff`, `fm_compare_flights`) accept `X-Polar-License-Key`, `PAYMENT-SIGNATURE` (also `X-PAYMENT` or `Authorization: Payment <payload>`; Base Mainnet x402 v2 USDC), or `Authorization: Bearer <token>`, failing closed with HTTP `402` + `PAYMENT-REQUIRED`.
- A licence key counts only when Polar reports it `granted`, unexpired, and issued by `POLAR_ORG_ID` for the benefit in `POLAR_BENEFIT_ID`; a server without `POLAR_BENEFIT_ID` refuses every licence key.
- One x402 payment pays for one call: a metered `tools/call` inside a JSON-RPC batch is refused with `-32600` and nothing is verified or settled for it.

## Exit Codes

- `0`: success
- `1`: unexpected runtime error
- `2`: CLI usage or input validation error (`ERR_INVALID_JSON` for a JSON file that does not parse, `ERR_MISSING_FLAG_VALUE` when a flag is followed by another flag; write `--file=<value>` for a value that starts with `--`)
- `3`: file I/O, missing path (`ERR_FILE_NOT_FOUND`), or symlink rejection
- `4`: corrupt or unrecognized flight-log binary format
- `5`: payload size limit exceeded or permission error (`ERR_PERMISSION_DENIED`)
- `130`: `SIGINT` / `SIGTERM` shutdown

## License

Commercial Software License, all rights reserved. The commercial licence is `COMMERCIAL_LICENSE.md` in the public GitHub repository, where `LICENSE` is the MIT licence for the documentation, manifests and skill files.
- Commercial Pro license key (`$29`, up to 3 devices/clients) and hosted pay-per-call access available via Polar.sh (`https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?utm_source=github&utm_medium=listing&utm_campaign=flightmortem&utm_content=readme&utm_term=en`) and Base Mainnet USDC x402.
