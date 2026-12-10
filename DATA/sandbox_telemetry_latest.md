# sandbox_telemetry_parse — 2026-12-10 21:36:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3895180 lines=8624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8606 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8606} |
| `chromeGpuPssKb` | {'int': 8606} |
| `chromeOtherPssKb` | {'int': 8606} |
| `chromeProcesses` | {'int': 8606} |
| `chromeProfiles` | {'int': 8606} |
| `chromeRendererMaxPssKb` | {'int': 8606} |
| `chromeRendererPssKb` | {'int': 8606} |
| `chromeRenderers` | {'int': 8606} |
| `chromeTabs` | {'int': 8606} |
| `chromeTabsProbedProfiles` | {'int': 8606} |
| `chromeUtilityPssKb` | {'int': 8606} |
| `desktopPssKb` | {'int': 8606} |
| `hostPssKb` | {'int': 8606} |
| `kind` | {'str': 8606} |
| `memAvailableKb` | {'int': 8606} |
| `memTotalKb` | {'int': 8606} |
| `otherPssKb` | {'int': 8606} |
| `processes` | {'int': 8606} |
| `pssFallbackProcesses` | {'int': 8606} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
