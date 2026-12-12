# sandbox_telemetry_parse — 2026-12-12 13:42:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4599832 lines=10475
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10106 |
| `store_fuse_start` | 351 |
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
| `chromeBrowserPssKb` | {'int': 10106} |
| `chromeGpuPssKb` | {'int': 10106} |
| `chromeOtherPssKb` | {'int': 10106} |
| `chromeProcesses` | {'int': 10106} |
| `chromeProfiles` | {'int': 10106} |
| `chromeRendererMaxPssKb` | {'int': 10106} |
| `chromeRendererPssKb` | {'int': 10106} |
| `chromeRenderers` | {'int': 10106} |
| `chromeTabs` | {'int': 10106} |
| `chromeTabsProbedProfiles` | {'int': 10106} |
| `chromeUtilityPssKb` | {'int': 10106} |
| `desktopPssKb` | {'int': 10106} |
| `hostPssKb` | {'int': 10106} |
| `kind` | {'str': 10106} |
| `memAvailableKb` | {'int': 10106} |
| `memTotalKb` | {'int': 10106} |
| `otherPssKb` | {'int': 10106} |
| `processes` | {'int': 10106} |
| `pssFallbackProcesses` | {'int': 10106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 351} |
| `kind` | {'str': 351} |
| `source` | {'str': 351} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
