# sandbox_telemetry_parse — 2026-12-08 23:31:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2966240 lines=6568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6554 |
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
| `chromeBrowserPssKb` | {'int': 6554} |
| `chromeGpuPssKb` | {'int': 6554} |
| `chromeOtherPssKb` | {'int': 6554} |
| `chromeProcesses` | {'int': 6554} |
| `chromeProfiles` | {'int': 6554} |
| `chromeRendererMaxPssKb` | {'int': 6554} |
| `chromeRendererPssKb` | {'int': 6554} |
| `chromeRenderers` | {'int': 6554} |
| `chromeTabs` | {'int': 6554} |
| `chromeTabsProbedProfiles` | {'int': 6554} |
| `chromeUtilityPssKb` | {'int': 6554} |
| `desktopPssKb` | {'int': 6554} |
| `hostPssKb` | {'int': 6554} |
| `kind` | {'str': 6554} |
| `memAvailableKb` | {'int': 6554} |
| `memTotalKb` | {'int': 6554} |
| `otherPssKb` | {'int': 6554} |
| `processes` | {'int': 6554} |
| `pssFallbackProcesses` | {'int': 6554} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
