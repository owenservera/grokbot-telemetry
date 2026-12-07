# sandbox_telemetry_parse — 2026-12-07 05:35:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2104186 lines=4662
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4650 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4650} |
| `chromeGpuPssKb` | {'int': 4650} |
| `chromeOtherPssKb` | {'int': 4650} |
| `chromeProcesses` | {'int': 4650} |
| `chromeProfiles` | {'int': 4650} |
| `chromeRendererMaxPssKb` | {'int': 4650} |
| `chromeRendererPssKb` | {'int': 4650} |
| `chromeRenderers` | {'int': 4650} |
| `chromeTabs` | {'int': 4650} |
| `chromeTabsProbedProfiles` | {'int': 4650} |
| `chromeUtilityPssKb` | {'int': 4650} |
| `desktopPssKb` | {'int': 4650} |
| `hostPssKb` | {'int': 4650} |
| `kind` | {'str': 4650} |
| `memAvailableKb` | {'int': 4650} |
| `memTotalKb` | {'int': 4650} |
| `otherPssKb` | {'int': 4650} |
| `processes` | {'int': 4650} |
| `pssFallbackProcesses` | {'int': 4650} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
