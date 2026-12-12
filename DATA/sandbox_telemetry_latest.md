# sandbox_telemetry_parse — 2026-12-12 09:57:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4533538 lines=10295
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9966 |
| `store_fuse_start` | 311 |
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
| `chromeBrowserPssKb` | {'int': 9966} |
| `chromeGpuPssKb` | {'int': 9966} |
| `chromeOtherPssKb` | {'int': 9966} |
| `chromeProcesses` | {'int': 9966} |
| `chromeProfiles` | {'int': 9966} |
| `chromeRendererMaxPssKb` | {'int': 9966} |
| `chromeRendererPssKb` | {'int': 9966} |
| `chromeRenderers` | {'int': 9966} |
| `chromeTabs` | {'int': 9966} |
| `chromeTabsProbedProfiles` | {'int': 9966} |
| `chromeUtilityPssKb` | {'int': 9966} |
| `desktopPssKb` | {'int': 9966} |
| `hostPssKb` | {'int': 9966} |
| `kind` | {'str': 9966} |
| `memAvailableKb` | {'int': 9966} |
| `memTotalKb` | {'int': 9966} |
| `otherPssKb` | {'int': 9966} |
| `processes` | {'int': 9966} |
| `pssFallbackProcesses` | {'int': 9966} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 311} |
| `kind` | {'str': 311} |
| `source` | {'str': 311} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
