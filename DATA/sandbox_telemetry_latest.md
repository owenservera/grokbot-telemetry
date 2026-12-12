# sandbox_telemetry_parse — 2026-12-12 05:30:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4456411 lines=10086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9803 |
| `store_fuse_start` | 265 |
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
| `chromeBrowserPssKb` | {'int': 9803} |
| `chromeGpuPssKb` | {'int': 9803} |
| `chromeOtherPssKb` | {'int': 9803} |
| `chromeProcesses` | {'int': 9803} |
| `chromeProfiles` | {'int': 9803} |
| `chromeRendererMaxPssKb` | {'int': 9803} |
| `chromeRendererPssKb` | {'int': 9803} |
| `chromeRenderers` | {'int': 9803} |
| `chromeTabs` | {'int': 9803} |
| `chromeTabsProbedProfiles` | {'int': 9803} |
| `chromeUtilityPssKb` | {'int': 9803} |
| `desktopPssKb` | {'int': 9803} |
| `hostPssKb` | {'int': 9803} |
| `kind` | {'str': 9803} |
| `memAvailableKb` | {'int': 9803} |
| `memTotalKb` | {'int': 9803} |
| `otherPssKb` | {'int': 9803} |
| `processes` | {'int': 9803} |
| `pssFallbackProcesses` | {'int': 9803} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 265} |
| `kind` | {'str': 265} |
| `source` | {'str': 265} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
