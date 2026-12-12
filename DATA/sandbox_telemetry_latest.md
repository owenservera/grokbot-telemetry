# sandbox_telemetry_parse — 2026-12-12 04:53:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4444657 lines=10055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9778 |
| `store_fuse_start` | 259 |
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
| `chromeBrowserPssKb` | {'int': 9778} |
| `chromeGpuPssKb` | {'int': 9778} |
| `chromeOtherPssKb` | {'int': 9778} |
| `chromeProcesses` | {'int': 9778} |
| `chromeProfiles` | {'int': 9778} |
| `chromeRendererMaxPssKb` | {'int': 9778} |
| `chromeRendererPssKb` | {'int': 9778} |
| `chromeRenderers` | {'int': 9778} |
| `chromeTabs` | {'int': 9778} |
| `chromeTabsProbedProfiles` | {'int': 9778} |
| `chromeUtilityPssKb` | {'int': 9778} |
| `desktopPssKb` | {'int': 9778} |
| `hostPssKb` | {'int': 9778} |
| `kind` | {'str': 9778} |
| `memAvailableKb` | {'int': 9778} |
| `memTotalKb` | {'int': 9778} |
| `otherPssKb` | {'int': 9778} |
| `processes` | {'int': 9778} |
| `pssFallbackProcesses` | {'int': 9778} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 259} |
| `kind` | {'str': 259} |
| `source` | {'str': 259} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
