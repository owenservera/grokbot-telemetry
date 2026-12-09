# sandbox_telemetry_parse — 2026-12-09 09:41:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3164280 lines=7006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6992 |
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
| `chromeBrowserPssKb` | {'int': 6992} |
| `chromeGpuPssKb` | {'int': 6992} |
| `chromeOtherPssKb` | {'int': 6992} |
| `chromeProcesses` | {'int': 6992} |
| `chromeProfiles` | {'int': 6992} |
| `chromeRendererMaxPssKb` | {'int': 6992} |
| `chromeRendererPssKb` | {'int': 6992} |
| `chromeRenderers` | {'int': 6992} |
| `chromeTabs` | {'int': 6992} |
| `chromeTabsProbedProfiles` | {'int': 6992} |
| `chromeUtilityPssKb` | {'int': 6992} |
| `desktopPssKb` | {'int': 6992} |
| `hostPssKb` | {'int': 6992} |
| `kind` | {'str': 6992} |
| `memAvailableKb` | {'int': 6992} |
| `memTotalKb` | {'int': 6992} |
| `otherPssKb` | {'int': 6992} |
| `processes` | {'int': 6992} |
| `pssFallbackProcesses` | {'int': 6992} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
