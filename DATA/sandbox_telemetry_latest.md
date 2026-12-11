# sandbox_telemetry_parse — 2026-12-11 06:39:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4064544 lines=9039
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8972 |
| `store_fuse_start` | 49 |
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
| `chromeBrowserPssKb` | {'int': 8972} |
| `chromeGpuPssKb` | {'int': 8972} |
| `chromeOtherPssKb` | {'int': 8972} |
| `chromeProcesses` | {'int': 8972} |
| `chromeProfiles` | {'int': 8972} |
| `chromeRendererMaxPssKb` | {'int': 8972} |
| `chromeRendererPssKb` | {'int': 8972} |
| `chromeRenderers` | {'int': 8972} |
| `chromeTabs` | {'int': 8972} |
| `chromeTabsProbedProfiles` | {'int': 8972} |
| `chromeUtilityPssKb` | {'int': 8972} |
| `desktopPssKb` | {'int': 8972} |
| `hostPssKb` | {'int': 8972} |
| `kind` | {'str': 8972} |
| `memAvailableKb` | {'int': 8972} |
| `memTotalKb` | {'int': 8972} |
| `otherPssKb` | {'int': 8972} |
| `processes` | {'int': 8972} |
| `pssFallbackProcesses` | {'int': 8972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 49} |
| `kind` | {'str': 49} |
| `source` | {'str': 49} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
