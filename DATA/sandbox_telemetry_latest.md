# sandbox_telemetry_parse — 2026-12-11 11:18:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4146133 lines=9252
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9146 |
| `store_fuse_start` | 88 |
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
| `chromeBrowserPssKb` | {'int': 9146} |
| `chromeGpuPssKb` | {'int': 9146} |
| `chromeOtherPssKb` | {'int': 9146} |
| `chromeProcesses` | {'int': 9146} |
| `chromeProfiles` | {'int': 9146} |
| `chromeRendererMaxPssKb` | {'int': 9146} |
| `chromeRendererPssKb` | {'int': 9146} |
| `chromeRenderers` | {'int': 9146} |
| `chromeTabs` | {'int': 9146} |
| `chromeTabsProbedProfiles` | {'int': 9146} |
| `chromeUtilityPssKb` | {'int': 9146} |
| `desktopPssKb` | {'int': 9146} |
| `hostPssKb` | {'int': 9146} |
| `kind` | {'str': 9146} |
| `memAvailableKb` | {'int': 9146} |
| `memTotalKb` | {'int': 9146} |
| `otherPssKb` | {'int': 9146} |
| `processes` | {'int': 9146} |
| `pssFallbackProcesses` | {'int': 9146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 88} |
| `kind` | {'str': 88} |
| `source` | {'str': 88} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
