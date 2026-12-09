# sandbox_telemetry_parse — 2026-12-09 12:51:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3228051 lines=7147
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7133 |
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
| `chromeBrowserPssKb` | {'int': 7133} |
| `chromeGpuPssKb` | {'int': 7133} |
| `chromeOtherPssKb` | {'int': 7133} |
| `chromeProcesses` | {'int': 7133} |
| `chromeProfiles` | {'int': 7133} |
| `chromeRendererMaxPssKb` | {'int': 7133} |
| `chromeRendererPssKb` | {'int': 7133} |
| `chromeRenderers` | {'int': 7133} |
| `chromeTabs` | {'int': 7133} |
| `chromeTabsProbedProfiles` | {'int': 7133} |
| `chromeUtilityPssKb` | {'int': 7133} |
| `desktopPssKb` | {'int': 7133} |
| `hostPssKb` | {'int': 7133} |
| `kind` | {'str': 7133} |
| `memAvailableKb` | {'int': 7133} |
| `memTotalKb` | {'int': 7133} |
| `otherPssKb` | {'int': 7133} |
| `processes` | {'int': 7133} |
| `pssFallbackProcesses` | {'int': 7133} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
