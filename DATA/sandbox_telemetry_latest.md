# sandbox_telemetry_parse — 2026-12-08 19:09:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2877099 lines=6371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6357 |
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
| `chromeBrowserPssKb` | {'int': 6357} |
| `chromeGpuPssKb` | {'int': 6357} |
| `chromeOtherPssKb` | {'int': 6357} |
| `chromeProcesses` | {'int': 6357} |
| `chromeProfiles` | {'int': 6357} |
| `chromeRendererMaxPssKb` | {'int': 6357} |
| `chromeRendererPssKb` | {'int': 6357} |
| `chromeRenderers` | {'int': 6357} |
| `chromeTabs` | {'int': 6357} |
| `chromeTabsProbedProfiles` | {'int': 6357} |
| `chromeUtilityPssKb` | {'int': 6357} |
| `desktopPssKb` | {'int': 6357} |
| `hostPssKb` | {'int': 6357} |
| `kind` | {'str': 6357} |
| `memAvailableKb` | {'int': 6357} |
| `memTotalKb` | {'int': 6357} |
| `otherPssKb` | {'int': 6357} |
| `processes` | {'int': 6357} |
| `pssFallbackProcesses` | {'int': 6357} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
