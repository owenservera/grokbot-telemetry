# sandbox_telemetry_parse — 2026-12-12 03:42:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4427326 lines=10005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9742 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 9742} |
| `chromeGpuPssKb` | {'int': 9742} |
| `chromeOtherPssKb` | {'int': 9742} |
| `chromeProcesses` | {'int': 9742} |
| `chromeProfiles` | {'int': 9742} |
| `chromeRendererMaxPssKb` | {'int': 9742} |
| `chromeRendererPssKb` | {'int': 9742} |
| `chromeRenderers` | {'int': 9742} |
| `chromeTabs` | {'int': 9742} |
| `chromeTabsProbedProfiles` | {'int': 9742} |
| `chromeUtilityPssKb` | {'int': 9742} |
| `desktopPssKb` | {'int': 9742} |
| `hostPssKb` | {'int': 9742} |
| `kind` | {'str': 9742} |
| `memAvailableKb` | {'int': 9742} |
| `memTotalKb` | {'int': 9742} |
| `otherPssKb` | {'int': 9742} |
| `processes` | {'int': 9742} |
| `pssFallbackProcesses` | {'int': 9742} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
