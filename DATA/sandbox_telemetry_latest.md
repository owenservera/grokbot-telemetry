# sandbox_telemetry_parse — 2026-12-12 05:51:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4461758 lines=10102
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9814 |
| `store_fuse_start` | 270 |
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
| `chromeBrowserPssKb` | {'int': 9814} |
| `chromeGpuPssKb` | {'int': 9814} |
| `chromeOtherPssKb` | {'int': 9814} |
| `chromeProcesses` | {'int': 9814} |
| `chromeProfiles` | {'int': 9814} |
| `chromeRendererMaxPssKb` | {'int': 9814} |
| `chromeRendererPssKb` | {'int': 9814} |
| `chromeRenderers` | {'int': 9814} |
| `chromeTabs` | {'int': 9814} |
| `chromeTabsProbedProfiles` | {'int': 9814} |
| `chromeUtilityPssKb` | {'int': 9814} |
| `desktopPssKb` | {'int': 9814} |
| `hostPssKb` | {'int': 9814} |
| `kind` | {'str': 9814} |
| `memAvailableKb` | {'int': 9814} |
| `memTotalKb` | {'int': 9814} |
| `otherPssKb` | {'int': 9814} |
| `processes` | {'int': 9814} |
| `pssFallbackProcesses` | {'int': 9814} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 270} |
| `kind` | {'str': 270} |
| `source` | {'str': 270} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
