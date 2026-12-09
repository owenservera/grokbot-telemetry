# sandbox_telemetry_parse — 2026-12-09 06:50:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3109120 lines=6884
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6870 |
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
| `chromeBrowserPssKb` | {'int': 6870} |
| `chromeGpuPssKb` | {'int': 6870} |
| `chromeOtherPssKb` | {'int': 6870} |
| `chromeProcesses` | {'int': 6870} |
| `chromeProfiles` | {'int': 6870} |
| `chromeRendererMaxPssKb` | {'int': 6870} |
| `chromeRendererPssKb` | {'int': 6870} |
| `chromeRenderers` | {'int': 6870} |
| `chromeTabs` | {'int': 6870} |
| `chromeTabsProbedProfiles` | {'int': 6870} |
| `chromeUtilityPssKb` | {'int': 6870} |
| `desktopPssKb` | {'int': 6870} |
| `hostPssKb` | {'int': 6870} |
| `kind` | {'str': 6870} |
| `memAvailableKb` | {'int': 6870} |
| `memTotalKb` | {'int': 6870} |
| `otherPssKb` | {'int': 6870} |
| `processes` | {'int': 6870} |
| `pssFallbackProcesses` | {'int': 6870} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
