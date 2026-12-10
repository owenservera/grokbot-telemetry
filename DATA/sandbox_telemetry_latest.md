# sandbox_telemetry_parse — 2026-12-10 21:59:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3901974 lines=8639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8621 |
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
| `chromeBrowserPssKb` | {'int': 8621} |
| `chromeGpuPssKb` | {'int': 8621} |
| `chromeOtherPssKb` | {'int': 8621} |
| `chromeProcesses` | {'int': 8621} |
| `chromeProfiles` | {'int': 8621} |
| `chromeRendererMaxPssKb` | {'int': 8621} |
| `chromeRendererPssKb` | {'int': 8621} |
| `chromeRenderers` | {'int': 8621} |
| `chromeTabs` | {'int': 8621} |
| `chromeTabsProbedProfiles` | {'int': 8621} |
| `chromeUtilityPssKb` | {'int': 8621} |
| `desktopPssKb` | {'int': 8621} |
| `hostPssKb` | {'int': 8621} |
| `kind` | {'str': 8621} |
| `memAvailableKb` | {'int': 8621} |
| `memTotalKb` | {'int': 8621} |
| `otherPssKb` | {'int': 8621} |
| `processes` | {'int': 8621} |
| `pssFallbackProcesses` | {'int': 8621} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
