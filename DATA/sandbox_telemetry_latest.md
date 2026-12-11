# sandbox_telemetry_parse — 2026-12-12 00:40:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4379805 lines=9874
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9642 |
| `store_fuse_start` | 214 |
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
| `chromeBrowserPssKb` | {'int': 9642} |
| `chromeGpuPssKb` | {'int': 9642} |
| `chromeOtherPssKb` | {'int': 9642} |
| `chromeProcesses` | {'int': 9642} |
| `chromeProfiles` | {'int': 9642} |
| `chromeRendererMaxPssKb` | {'int': 9642} |
| `chromeRendererPssKb` | {'int': 9642} |
| `chromeRenderers` | {'int': 9642} |
| `chromeTabs` | {'int': 9642} |
| `chromeTabsProbedProfiles` | {'int': 9642} |
| `chromeUtilityPssKb` | {'int': 9642} |
| `desktopPssKb` | {'int': 9642} |
| `hostPssKb` | {'int': 9642} |
| `kind` | {'str': 9642} |
| `memAvailableKb` | {'int': 9642} |
| `memTotalKb` | {'int': 9642} |
| `otherPssKb` | {'int': 9642} |
| `processes` | {'int': 9642} |
| `pssFallbackProcesses` | {'int': 9642} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 214} |
| `kind` | {'str': 214} |
| `source` | {'str': 214} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
