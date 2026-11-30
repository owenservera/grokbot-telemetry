# sandbox_telemetry_parse — 2026-11-30 10:57:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1824084 lines=4038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4030 |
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
| `chromeBrowserPssKb` | {'int': 4030} |
| `chromeGpuPssKb` | {'int': 4030} |
| `chromeOtherPssKb` | {'int': 4030} |
| `chromeProcesses` | {'int': 4030} |
| `chromeProfiles` | {'int': 4030} |
| `chromeRendererMaxPssKb` | {'int': 4030} |
| `chromeRendererPssKb` | {'int': 4030} |
| `chromeRenderers` | {'int': 4030} |
| `chromeTabs` | {'int': 4030} |
| `chromeTabsProbedProfiles` | {'int': 4030} |
| `chromeUtilityPssKb` | {'int': 4030} |
| `desktopPssKb` | {'int': 4030} |
| `hostPssKb` | {'int': 4030} |
| `kind` | {'str': 4030} |
| `memAvailableKb` | {'int': 4030} |
| `memTotalKb` | {'int': 4030} |
| `otherPssKb` | {'int': 4030} |
| `processes` | {'int': 4030} |
| `pssFallbackProcesses` | {'int': 4030} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
