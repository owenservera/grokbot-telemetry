# sandbox_telemetry_parse — 2026-12-11 17:32:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4258750 lines=9547
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9386 |
| `store_fuse_start` | 143 |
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
| `chromeBrowserPssKb` | {'int': 9386} |
| `chromeGpuPssKb` | {'int': 9386} |
| `chromeOtherPssKb` | {'int': 9386} |
| `chromeProcesses` | {'int': 9386} |
| `chromeProfiles` | {'int': 9386} |
| `chromeRendererMaxPssKb` | {'int': 9386} |
| `chromeRendererPssKb` | {'int': 9386} |
| `chromeRenderers` | {'int': 9386} |
| `chromeTabs` | {'int': 9386} |
| `chromeTabsProbedProfiles` | {'int': 9386} |
| `chromeUtilityPssKb` | {'int': 9386} |
| `desktopPssKb` | {'int': 9386} |
| `hostPssKb` | {'int': 9386} |
| `kind` | {'str': 9386} |
| `memAvailableKb` | {'int': 9386} |
| `memTotalKb` | {'int': 9386} |
| `otherPssKb` | {'int': 9386} |
| `processes` | {'int': 9386} |
| `pssFallbackProcesses` | {'int': 9386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 143} |
| `kind` | {'str': 143} |
| `source` | {'str': 143} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
