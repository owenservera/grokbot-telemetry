# sandbox_telemetry_parse — 2026-12-12 00:00:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4369709 lines=9845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9621 |
| `store_fuse_start` | 206 |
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
| `chromeBrowserPssKb` | {'int': 9621} |
| `chromeGpuPssKb` | {'int': 9621} |
| `chromeOtherPssKb` | {'int': 9621} |
| `chromeProcesses` | {'int': 9621} |
| `chromeProfiles` | {'int': 9621} |
| `chromeRendererMaxPssKb` | {'int': 9621} |
| `chromeRendererPssKb` | {'int': 9621} |
| `chromeRenderers` | {'int': 9621} |
| `chromeTabs` | {'int': 9621} |
| `chromeTabsProbedProfiles` | {'int': 9621} |
| `chromeUtilityPssKb` | {'int': 9621} |
| `desktopPssKb` | {'int': 9621} |
| `hostPssKb` | {'int': 9621} |
| `kind` | {'str': 9621} |
| `memAvailableKb` | {'int': 9621} |
| `memTotalKb` | {'int': 9621} |
| `otherPssKb` | {'int': 9621} |
| `processes` | {'int': 9621} |
| `pssFallbackProcesses` | {'int': 9621} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 206} |
| `kind` | {'str': 206} |
| `source` | {'str': 206} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
