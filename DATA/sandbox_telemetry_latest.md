# sandbox_telemetry_parse — 2026-12-11 04:33:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4025074 lines=8935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8888 |
| `store_fuse_start` | 29 |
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
| `chromeBrowserPssKb` | {'int': 8888} |
| `chromeGpuPssKb` | {'int': 8888} |
| `chromeOtherPssKb` | {'int': 8888} |
| `chromeProcesses` | {'int': 8888} |
| `chromeProfiles` | {'int': 8888} |
| `chromeRendererMaxPssKb` | {'int': 8888} |
| `chromeRendererPssKb` | {'int': 8888} |
| `chromeRenderers` | {'int': 8888} |
| `chromeTabs` | {'int': 8888} |
| `chromeTabsProbedProfiles` | {'int': 8888} |
| `chromeUtilityPssKb` | {'int': 8888} |
| `desktopPssKb` | {'int': 8888} |
| `hostPssKb` | {'int': 8888} |
| `kind` | {'str': 8888} |
| `memAvailableKb` | {'int': 8888} |
| `memTotalKb` | {'int': 8888} |
| `otherPssKb` | {'int': 8888} |
| `processes` | {'int': 8888} |
| `pssFallbackProcesses` | {'int': 8888} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 29} |
| `kind` | {'str': 29} |
| `source` | {'str': 29} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
