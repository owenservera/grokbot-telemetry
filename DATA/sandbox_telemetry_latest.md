# sandbox_telemetry_parse — 2026-12-12 14:38:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4618366 lines=10521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10146 |
| `store_fuse_start` | 357 |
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
| `chromeBrowserPssKb` | {'int': 10146} |
| `chromeGpuPssKb` | {'int': 10146} |
| `chromeOtherPssKb` | {'int': 10146} |
| `chromeProcesses` | {'int': 10146} |
| `chromeProfiles` | {'int': 10146} |
| `chromeRendererMaxPssKb` | {'int': 10146} |
| `chromeRendererPssKb` | {'int': 10146} |
| `chromeRenderers` | {'int': 10146} |
| `chromeTabs` | {'int': 10146} |
| `chromeTabsProbedProfiles` | {'int': 10146} |
| `chromeUtilityPssKb` | {'int': 10146} |
| `desktopPssKb` | {'int': 10146} |
| `hostPssKb` | {'int': 10146} |
| `kind` | {'str': 10146} |
| `memAvailableKb` | {'int': 10146} |
| `memTotalKb` | {'int': 10146} |
| `otherPssKb` | {'int': 10146} |
| `processes` | {'int': 10146} |
| `pssFallbackProcesses` | {'int': 10146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 357} |
| `kind` | {'str': 357} |
| `source` | {'str': 357} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
