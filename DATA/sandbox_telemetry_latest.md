# sandbox_telemetry_parse — 2026-12-05 20:41:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1468048 lines=3256
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3244 |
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
| `chromeBrowserPssKb` | {'int': 3244} |
| `chromeGpuPssKb` | {'int': 3244} |
| `chromeOtherPssKb` | {'int': 3244} |
| `chromeProcesses` | {'int': 3244} |
| `chromeProfiles` | {'int': 3244} |
| `chromeRendererMaxPssKb` | {'int': 3244} |
| `chromeRendererPssKb` | {'int': 3244} |
| `chromeRenderers` | {'int': 3244} |
| `chromeTabs` | {'int': 3244} |
| `chromeTabsProbedProfiles` | {'int': 3244} |
| `chromeUtilityPssKb` | {'int': 3244} |
| `desktopPssKb` | {'int': 3244} |
| `hostPssKb` | {'int': 3244} |
| `kind` | {'str': 3244} |
| `memAvailableKb` | {'int': 3244} |
| `memTotalKb` | {'int': 3244} |
| `otherPssKb` | {'int': 3244} |
| `processes` | {'int': 3244} |
| `pssFallbackProcesses` | {'int': 3244} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
