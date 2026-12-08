# sandbox_telemetry_parse — 2026-12-08 19:20:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2880720 lines=6379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6365 |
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
| `chromeBrowserPssKb` | {'int': 6365} |
| `chromeGpuPssKb` | {'int': 6365} |
| `chromeOtherPssKb` | {'int': 6365} |
| `chromeProcesses` | {'int': 6365} |
| `chromeProfiles` | {'int': 6365} |
| `chromeRendererMaxPssKb` | {'int': 6365} |
| `chromeRendererPssKb` | {'int': 6365} |
| `chromeRenderers` | {'int': 6365} |
| `chromeTabs` | {'int': 6365} |
| `chromeTabsProbedProfiles` | {'int': 6365} |
| `chromeUtilityPssKb` | {'int': 6365} |
| `desktopPssKb` | {'int': 6365} |
| `hostPssKb` | {'int': 6365} |
| `kind` | {'str': 6365} |
| `memAvailableKb` | {'int': 6365} |
| `memTotalKb` | {'int': 6365} |
| `otherPssKb` | {'int': 6365} |
| `processes` | {'int': 6365} |
| `pssFallbackProcesses` | {'int': 6365} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
