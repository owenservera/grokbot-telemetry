# sandbox_telemetry_parse — 2026-12-11 06:59:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4071475 lines=9056
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8987 |
| `store_fuse_start` | 51 |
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
| `chromeBrowserPssKb` | {'int': 8987} |
| `chromeGpuPssKb` | {'int': 8987} |
| `chromeOtherPssKb` | {'int': 8987} |
| `chromeProcesses` | {'int': 8987} |
| `chromeProfiles` | {'int': 8987} |
| `chromeRendererMaxPssKb` | {'int': 8987} |
| `chromeRendererPssKb` | {'int': 8987} |
| `chromeRenderers` | {'int': 8987} |
| `chromeTabs` | {'int': 8987} |
| `chromeTabsProbedProfiles` | {'int': 8987} |
| `chromeUtilityPssKb` | {'int': 8987} |
| `desktopPssKb` | {'int': 8987} |
| `hostPssKb` | {'int': 8987} |
| `kind` | {'str': 8987} |
| `memAvailableKb` | {'int': 8987} |
| `memTotalKb` | {'int': 8987} |
| `otherPssKb` | {'int': 8987} |
| `processes` | {'int': 8987} |
| `pssFallbackProcesses` | {'int': 8987} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 51} |
| `kind` | {'str': 51} |
| `source` | {'str': 51} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
