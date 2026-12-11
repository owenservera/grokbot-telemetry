# sandbox_telemetry_parse — 2026-12-11 07:16:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4076749 lines=9071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8998 |
| `store_fuse_start` | 55 |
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
| `chromeBrowserPssKb` | {'int': 8998} |
| `chromeGpuPssKb` | {'int': 8998} |
| `chromeOtherPssKb` | {'int': 8998} |
| `chromeProcesses` | {'int': 8998} |
| `chromeProfiles` | {'int': 8998} |
| `chromeRendererMaxPssKb` | {'int': 8998} |
| `chromeRendererPssKb` | {'int': 8998} |
| `chromeRenderers` | {'int': 8998} |
| `chromeTabs` | {'int': 8998} |
| `chromeTabsProbedProfiles` | {'int': 8998} |
| `chromeUtilityPssKb` | {'int': 8998} |
| `desktopPssKb` | {'int': 8998} |
| `hostPssKb` | {'int': 8998} |
| `kind` | {'str': 8998} |
| `memAvailableKb` | {'int': 8998} |
| `memTotalKb` | {'int': 8998} |
| `otherPssKb` | {'int': 8998} |
| `processes` | {'int': 8998} |
| `pssFallbackProcesses` | {'int': 8998} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 55} |
| `kind` | {'str': 55} |
| `source` | {'str': 55} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
