# sandbox_telemetry_parse — 2026-12-10 04:55:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3551319 lines=7863
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7847 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7847} |
| `chromeGpuPssKb` | {'int': 7847} |
| `chromeOtherPssKb` | {'int': 7847} |
| `chromeProcesses` | {'int': 7847} |
| `chromeProfiles` | {'int': 7847} |
| `chromeRendererMaxPssKb` | {'int': 7847} |
| `chromeRendererPssKb` | {'int': 7847} |
| `chromeRenderers` | {'int': 7847} |
| `chromeTabs` | {'int': 7847} |
| `chromeTabsProbedProfiles` | {'int': 7847} |
| `chromeUtilityPssKb` | {'int': 7847} |
| `desktopPssKb` | {'int': 7847} |
| `hostPssKb` | {'int': 7847} |
| `kind` | {'str': 7847} |
| `memAvailableKb` | {'int': 7847} |
| `memTotalKb` | {'int': 7847} |
| `otherPssKb` | {'int': 7847} |
| `processes` | {'int': 7847} |
| `pssFallbackProcesses` | {'int': 7847} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
