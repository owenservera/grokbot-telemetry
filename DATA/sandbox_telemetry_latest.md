# sandbox_telemetry_parse — 2026-12-07 00:16:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2003213 lines=4439
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4427 |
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
| `chromeBrowserPssKb` | {'int': 4427} |
| `chromeGpuPssKb` | {'int': 4427} |
| `chromeOtherPssKb` | {'int': 4427} |
| `chromeProcesses` | {'int': 4427} |
| `chromeProfiles` | {'int': 4427} |
| `chromeRendererMaxPssKb` | {'int': 4427} |
| `chromeRendererPssKb` | {'int': 4427} |
| `chromeRenderers` | {'int': 4427} |
| `chromeTabs` | {'int': 4427} |
| `chromeTabsProbedProfiles` | {'int': 4427} |
| `chromeUtilityPssKb` | {'int': 4427} |
| `desktopPssKb` | {'int': 4427} |
| `hostPssKb` | {'int': 4427} |
| `kind` | {'str': 4427} |
| `memAvailableKb` | {'int': 4427} |
| `memTotalKb` | {'int': 4427} |
| `otherPssKb` | {'int': 4427} |
| `processes` | {'int': 4427} |
| `pssFallbackProcesses` | {'int': 4427} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
