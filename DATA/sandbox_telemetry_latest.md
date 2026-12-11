# sandbox_telemetry_parse — 2026-12-11 15:34:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4223041 lines=9453
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9310 |
| `store_fuse_start` | 125 |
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
| `chromeBrowserPssKb` | {'int': 9310} |
| `chromeGpuPssKb` | {'int': 9310} |
| `chromeOtherPssKb` | {'int': 9310} |
| `chromeProcesses` | {'int': 9310} |
| `chromeProfiles` | {'int': 9310} |
| `chromeRendererMaxPssKb` | {'int': 9310} |
| `chromeRendererPssKb` | {'int': 9310} |
| `chromeRenderers` | {'int': 9310} |
| `chromeTabs` | {'int': 9310} |
| `chromeTabsProbedProfiles` | {'int': 9310} |
| `chromeUtilityPssKb` | {'int': 9310} |
| `desktopPssKb` | {'int': 9310} |
| `hostPssKb` | {'int': 9310} |
| `kind` | {'str': 9310} |
| `memAvailableKb` | {'int': 9310} |
| `memTotalKb` | {'int': 9310} |
| `otherPssKb` | {'int': 9310} |
| `processes` | {'int': 9310} |
| `pssFallbackProcesses` | {'int': 9310} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 125} |
| `kind` | {'str': 125} |
| `source` | {'str': 125} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
