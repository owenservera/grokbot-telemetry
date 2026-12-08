# sandbox_telemetry_parse — 2026-12-08 13:40:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2776035 lines=6146
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6134 |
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
| `chromeBrowserPssKb` | {'int': 6134} |
| `chromeGpuPssKb` | {'int': 6134} |
| `chromeOtherPssKb` | {'int': 6134} |
| `chromeProcesses` | {'int': 6134} |
| `chromeProfiles` | {'int': 6134} |
| `chromeRendererMaxPssKb` | {'int': 6134} |
| `chromeRendererPssKb` | {'int': 6134} |
| `chromeRenderers` | {'int': 6134} |
| `chromeTabs` | {'int': 6134} |
| `chromeTabsProbedProfiles` | {'int': 6134} |
| `chromeUtilityPssKb` | {'int': 6134} |
| `desktopPssKb` | {'int': 6134} |
| `hostPssKb` | {'int': 6134} |
| `kind` | {'str': 6134} |
| `memAvailableKb` | {'int': 6134} |
| `memTotalKb` | {'int': 6134} |
| `otherPssKb` | {'int': 6134} |
| `processes` | {'int': 6134} |
| `pssFallbackProcesses` | {'int': 6134} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
