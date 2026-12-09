# sandbox_telemetry_parse — 2026-12-09 05:37:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3086061 lines=6833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6819 |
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
| `chromeBrowserPssKb` | {'int': 6819} |
| `chromeGpuPssKb` | {'int': 6819} |
| `chromeOtherPssKb` | {'int': 6819} |
| `chromeProcesses` | {'int': 6819} |
| `chromeProfiles` | {'int': 6819} |
| `chromeRendererMaxPssKb` | {'int': 6819} |
| `chromeRendererPssKb` | {'int': 6819} |
| `chromeRenderers` | {'int': 6819} |
| `chromeTabs` | {'int': 6819} |
| `chromeTabsProbedProfiles` | {'int': 6819} |
| `chromeUtilityPssKb` | {'int': 6819} |
| `desktopPssKb` | {'int': 6819} |
| `hostPssKb` | {'int': 6819} |
| `kind` | {'str': 6819} |
| `memAvailableKb` | {'int': 6819} |
| `memTotalKb` | {'int': 6819} |
| `otherPssKb` | {'int': 6819} |
| `processes` | {'int': 6819} |
| `pssFallbackProcesses` | {'int': 6819} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
