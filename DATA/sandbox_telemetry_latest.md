# sandbox_telemetry_parse — 2026-12-09 11:40:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3204082 lines=7094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7080 |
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
| `chromeBrowserPssKb` | {'int': 7080} |
| `chromeGpuPssKb` | {'int': 7080} |
| `chromeOtherPssKb` | {'int': 7080} |
| `chromeProcesses` | {'int': 7080} |
| `chromeProfiles` | {'int': 7080} |
| `chromeRendererMaxPssKb` | {'int': 7080} |
| `chromeRendererPssKb` | {'int': 7080} |
| `chromeRenderers` | {'int': 7080} |
| `chromeTabs` | {'int': 7080} |
| `chromeTabsProbedProfiles` | {'int': 7080} |
| `chromeUtilityPssKb` | {'int': 7080} |
| `desktopPssKb` | {'int': 7080} |
| `hostPssKb` | {'int': 7080} |
| `kind` | {'str': 7080} |
| `memAvailableKb` | {'int': 7080} |
| `memTotalKb` | {'int': 7080} |
| `otherPssKb` | {'int': 7080} |
| `processes` | {'int': 7080} |
| `pssFallbackProcesses` | {'int': 7080} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
