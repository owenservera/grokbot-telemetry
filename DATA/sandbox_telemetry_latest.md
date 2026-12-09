# sandbox_telemetry_parse — 2026-12-09 15:51:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3288685 lines=7281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7267 |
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
| `chromeBrowserPssKb` | {'int': 7267} |
| `chromeGpuPssKb` | {'int': 7267} |
| `chromeOtherPssKb` | {'int': 7267} |
| `chromeProcesses` | {'int': 7267} |
| `chromeProfiles` | {'int': 7267} |
| `chromeRendererMaxPssKb` | {'int': 7267} |
| `chromeRendererPssKb` | {'int': 7267} |
| `chromeRenderers` | {'int': 7267} |
| `chromeTabs` | {'int': 7267} |
| `chromeTabsProbedProfiles` | {'int': 7267} |
| `chromeUtilityPssKb` | {'int': 7267} |
| `desktopPssKb` | {'int': 7267} |
| `hostPssKb` | {'int': 7267} |
| `kind` | {'str': 7267} |
| `memAvailableKb` | {'int': 7267} |
| `memTotalKb` | {'int': 7267} |
| `otherPssKb` | {'int': 7267} |
| `processes` | {'int': 7267} |
| `pssFallbackProcesses` | {'int': 7267} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
