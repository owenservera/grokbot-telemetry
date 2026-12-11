# sandbox_telemetry_parse — 2026-12-11 18:44:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4278270 lines=9601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9427 |
| `store_fuse_start` | 156 |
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
| `chromeBrowserPssKb` | {'int': 9427} |
| `chromeGpuPssKb` | {'int': 9427} |
| `chromeOtherPssKb` | {'int': 9427} |
| `chromeProcesses` | {'int': 9427} |
| `chromeProfiles` | {'int': 9427} |
| `chromeRendererMaxPssKb` | {'int': 9427} |
| `chromeRendererPssKb` | {'int': 9427} |
| `chromeRenderers` | {'int': 9427} |
| `chromeTabs` | {'int': 9427} |
| `chromeTabsProbedProfiles` | {'int': 9427} |
| `chromeUtilityPssKb` | {'int': 9427} |
| `desktopPssKb` | {'int': 9427} |
| `hostPssKb` | {'int': 9427} |
| `kind` | {'str': 9427} |
| `memAvailableKb` | {'int': 9427} |
| `memTotalKb` | {'int': 9427} |
| `otherPssKb` | {'int': 9427} |
| `processes` | {'int': 9427} |
| `pssFallbackProcesses` | {'int': 9427} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 156} |
| `kind` | {'str': 156} |
| `source` | {'str': 156} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
