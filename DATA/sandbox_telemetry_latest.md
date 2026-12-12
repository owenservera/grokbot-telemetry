# sandbox_telemetry_parse — 2026-12-12 11:55:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4569022 lines=10391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10041 |
| `store_fuse_start` | 332 |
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
| `chromeBrowserPssKb` | {'int': 10041} |
| `chromeGpuPssKb` | {'int': 10041} |
| `chromeOtherPssKb` | {'int': 10041} |
| `chromeProcesses` | {'int': 10041} |
| `chromeProfiles` | {'int': 10041} |
| `chromeRendererMaxPssKb` | {'int': 10041} |
| `chromeRendererPssKb` | {'int': 10041} |
| `chromeRenderers` | {'int': 10041} |
| `chromeTabs` | {'int': 10041} |
| `chromeTabsProbedProfiles` | {'int': 10041} |
| `chromeUtilityPssKb` | {'int': 10041} |
| `desktopPssKb` | {'int': 10041} |
| `hostPssKb` | {'int': 10041} |
| `kind` | {'str': 10041} |
| `memAvailableKb` | {'int': 10041} |
| `memTotalKb` | {'int': 10041} |
| `otherPssKb` | {'int': 10041} |
| `processes` | {'int': 10041} |
| `pssFallbackProcesses` | {'int': 10041} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 332} |
| `kind` | {'str': 332} |
| `source` | {'str': 332} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
