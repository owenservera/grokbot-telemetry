# sandbox_telemetry_parse — 2026-12-09 07:35:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3123589 lines=6916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6902 |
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
| `chromeBrowserPssKb` | {'int': 6902} |
| `chromeGpuPssKb` | {'int': 6902} |
| `chromeOtherPssKb` | {'int': 6902} |
| `chromeProcesses` | {'int': 6902} |
| `chromeProfiles` | {'int': 6902} |
| `chromeRendererMaxPssKb` | {'int': 6902} |
| `chromeRendererPssKb` | {'int': 6902} |
| `chromeRenderers` | {'int': 6902} |
| `chromeTabs` | {'int': 6902} |
| `chromeTabsProbedProfiles` | {'int': 6902} |
| `chromeUtilityPssKb` | {'int': 6902} |
| `desktopPssKb` | {'int': 6902} |
| `hostPssKb` | {'int': 6902} |
| `kind` | {'str': 6902} |
| `memAvailableKb` | {'int': 6902} |
| `memTotalKb` | {'int': 6902} |
| `otherPssKb` | {'int': 6902} |
| `processes` | {'int': 6902} |
| `pssFallbackProcesses` | {'int': 6902} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
