# sandbox_telemetry_parse — 2026-12-09 04:38:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3064348 lines=6785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6771 |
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
| `chromeBrowserPssKb` | {'int': 6771} |
| `chromeGpuPssKb` | {'int': 6771} |
| `chromeOtherPssKb` | {'int': 6771} |
| `chromeProcesses` | {'int': 6771} |
| `chromeProfiles` | {'int': 6771} |
| `chromeRendererMaxPssKb` | {'int': 6771} |
| `chromeRendererPssKb` | {'int': 6771} |
| `chromeRenderers` | {'int': 6771} |
| `chromeTabs` | {'int': 6771} |
| `chromeTabsProbedProfiles` | {'int': 6771} |
| `chromeUtilityPssKb` | {'int': 6771} |
| `desktopPssKb` | {'int': 6771} |
| `hostPssKb` | {'int': 6771} |
| `kind` | {'str': 6771} |
| `memAvailableKb` | {'int': 6771} |
| `memTotalKb` | {'int': 6771} |
| `otherPssKb` | {'int': 6771} |
| `processes` | {'int': 6771} |
| `pssFallbackProcesses` | {'int': 6771} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
