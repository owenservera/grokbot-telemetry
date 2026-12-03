# sandbox_telemetry_parse — 2026-12-03 23:47:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=640369 lines=1424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1414 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1414} |
| `chromeGpuPssKb` | {'int': 1414} |
| `chromeOtherPssKb` | {'int': 1414} |
| `chromeProcesses` | {'int': 1414} |
| `chromeProfiles` | {'int': 1414} |
| `chromeRendererMaxPssKb` | {'int': 1414} |
| `chromeRendererPssKb` | {'int': 1414} |
| `chromeRenderers` | {'int': 1414} |
| `chromeTabs` | {'int': 1414} |
| `chromeTabsProbedProfiles` | {'int': 1414} |
| `chromeUtilityPssKb` | {'int': 1414} |
| `desktopPssKb` | {'int': 1414} |
| `hostPssKb` | {'int': 1414} |
| `kind` | {'str': 1414} |
| `memAvailableKb` | {'int': 1414} |
| `memTotalKb` | {'int': 1414} |
| `otherPssKb` | {'int': 1414} |
| `processes` | {'int': 1414} |
| `pssFallbackProcesses` | {'int': 1414} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
