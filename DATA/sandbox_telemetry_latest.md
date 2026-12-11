# sandbox_telemetry_parse — 2026-12-11 03:27:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4006079 lines=8883
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8848 |
| `store_fuse_start` | 17 |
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
| `chromeBrowserPssKb` | {'int': 8848} |
| `chromeGpuPssKb` | {'int': 8848} |
| `chromeOtherPssKb` | {'int': 8848} |
| `chromeProcesses` | {'int': 8848} |
| `chromeProfiles` | {'int': 8848} |
| `chromeRendererMaxPssKb` | {'int': 8848} |
| `chromeRendererPssKb` | {'int': 8848} |
| `chromeRenderers` | {'int': 8848} |
| `chromeTabs` | {'int': 8848} |
| `chromeTabsProbedProfiles` | {'int': 8848} |
| `chromeUtilityPssKb` | {'int': 8848} |
| `desktopPssKb` | {'int': 8848} |
| `hostPssKb` | {'int': 8848} |
| `kind` | {'str': 8848} |
| `memAvailableKb` | {'int': 8848} |
| `memTotalKb` | {'int': 8848} |
| `otherPssKb` | {'int': 8848} |
| `processes` | {'int': 8848} |
| `pssFallbackProcesses` | {'int': 8848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 17} |
| `kind` | {'str': 17} |
| `source` | {'str': 17} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
