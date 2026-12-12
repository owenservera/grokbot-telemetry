# sandbox_telemetry_parse — 2026-12-12 05:25:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4453999 lines=10079
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9798 |
| `store_fuse_start` | 263 |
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
| `chromeBrowserPssKb` | {'int': 9798} |
| `chromeGpuPssKb` | {'int': 9798} |
| `chromeOtherPssKb` | {'int': 9798} |
| `chromeProcesses` | {'int': 9798} |
| `chromeProfiles` | {'int': 9798} |
| `chromeRendererMaxPssKb` | {'int': 9798} |
| `chromeRendererPssKb` | {'int': 9798} |
| `chromeRenderers` | {'int': 9798} |
| `chromeTabs` | {'int': 9798} |
| `chromeTabsProbedProfiles` | {'int': 9798} |
| `chromeUtilityPssKb` | {'int': 9798} |
| `desktopPssKb` | {'int': 9798} |
| `hostPssKb` | {'int': 9798} |
| `kind` | {'str': 9798} |
| `memAvailableKb` | {'int': 9798} |
| `memTotalKb` | {'int': 9798} |
| `otherPssKb` | {'int': 9798} |
| `processes` | {'int': 9798} |
| `pssFallbackProcesses` | {'int': 9798} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 263} |
| `kind` | {'str': 263} |
| `source` | {'str': 263} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
