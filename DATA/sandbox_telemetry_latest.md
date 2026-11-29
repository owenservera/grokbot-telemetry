# sandbox_telemetry_parse — 2026-11-29 13:54:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1416379 lines=3137
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3129 |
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
| `chromeBrowserPssKb` | {'int': 3129} |
| `chromeGpuPssKb` | {'int': 3129} |
| `chromeOtherPssKb` | {'int': 3129} |
| `chromeProcesses` | {'int': 3129} |
| `chromeProfiles` | {'int': 3129} |
| `chromeRendererMaxPssKb` | {'int': 3129} |
| `chromeRendererPssKb` | {'int': 3129} |
| `chromeRenderers` | {'int': 3129} |
| `chromeTabs` | {'int': 3129} |
| `chromeTabsProbedProfiles` | {'int': 3129} |
| `chromeUtilityPssKb` | {'int': 3129} |
| `desktopPssKb` | {'int': 3129} |
| `hostPssKb` | {'int': 3129} |
| `kind` | {'str': 3129} |
| `memAvailableKb` | {'int': 3129} |
| `memTotalKb` | {'int': 3129} |
| `otherPssKb` | {'int': 3129} |
| `processes` | {'int': 3129} |
| `pssFallbackProcesses` | {'int': 3129} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
