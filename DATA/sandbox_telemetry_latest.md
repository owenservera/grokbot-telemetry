# sandbox_telemetry_parse — 2026-12-11 21:45:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4335510 lines=9751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9549 |
| `store_fuse_start` | 184 |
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
| `chromeBrowserPssKb` | {'int': 9549} |
| `chromeGpuPssKb` | {'int': 9549} |
| `chromeOtherPssKb` | {'int': 9549} |
| `chromeProcesses` | {'int': 9549} |
| `chromeProfiles` | {'int': 9549} |
| `chromeRendererMaxPssKb` | {'int': 9549} |
| `chromeRendererPssKb` | {'int': 9549} |
| `chromeRenderers` | {'int': 9549} |
| `chromeTabs` | {'int': 9549} |
| `chromeTabsProbedProfiles` | {'int': 9549} |
| `chromeUtilityPssKb` | {'int': 9549} |
| `desktopPssKb` | {'int': 9549} |
| `hostPssKb` | {'int': 9549} |
| `kind` | {'str': 9549} |
| `memAvailableKb` | {'int': 9549} |
| `memTotalKb` | {'int': 9549} |
| `otherPssKb` | {'int': 9549} |
| `processes` | {'int': 9549} |
| `pssFallbackProcesses` | {'int': 9549} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 184} |
| `kind` | {'str': 184} |
| `source` | {'str': 184} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
