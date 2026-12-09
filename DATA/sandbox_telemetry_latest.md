# sandbox_telemetry_parse — 2026-12-09 11:04:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3192775 lines=7069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7055 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7055} |
| `chromeGpuPssKb` | {'int': 7055} |
| `chromeOtherPssKb` | {'int': 7055} |
| `chromeProcesses` | {'int': 7055} |
| `chromeProfiles` | {'int': 7055} |
| `chromeRendererMaxPssKb` | {'int': 7055} |
| `chromeRendererPssKb` | {'int': 7055} |
| `chromeRenderers` | {'int': 7055} |
| `chromeTabs` | {'int': 7055} |
| `chromeTabsProbedProfiles` | {'int': 7055} |
| `chromeUtilityPssKb` | {'int': 7055} |
| `desktopPssKb` | {'int': 7055} |
| `hostPssKb` | {'int': 7055} |
| `kind` | {'str': 7055} |
| `memAvailableKb` | {'int': 7055} |
| `memTotalKb` | {'int': 7055} |
| `otherPssKb` | {'int': 7055} |
| `processes` | {'int': 7055} |
| `pssFallbackProcesses` | {'int': 7055} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
