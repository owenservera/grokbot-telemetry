# sandbox_telemetry_parse — 2026-12-01 07:43:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2223053 lines=4920
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4912 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4912} |
| `chromeGpuPssKb` | {'int': 4912} |
| `chromeOtherPssKb` | {'int': 4912} |
| `chromeProcesses` | {'int': 4912} |
| `chromeProfiles` | {'int': 4912} |
| `chromeRendererMaxPssKb` | {'int': 4912} |
| `chromeRendererPssKb` | {'int': 4912} |
| `chromeRenderers` | {'int': 4912} |
| `chromeTabs` | {'int': 4912} |
| `chromeTabsProbedProfiles` | {'int': 4912} |
| `chromeUtilityPssKb` | {'int': 4912} |
| `desktopPssKb` | {'int': 4912} |
| `hostPssKb` | {'int': 4912} |
| `kind` | {'str': 4912} |
| `memAvailableKb` | {'int': 4912} |
| `memTotalKb` | {'int': 4912} |
| `otherPssKb` | {'int': 4912} |
| `processes` | {'int': 4912} |
| `pssFallbackProcesses` | {'int': 4912} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
