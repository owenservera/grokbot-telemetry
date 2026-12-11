# sandbox_telemetry_parse — 2026-12-11 04:25:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4022662 lines=8928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8883 |
| `store_fuse_start` | 27 |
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
| `chromeBrowserPssKb` | {'int': 8883} |
| `chromeGpuPssKb` | {'int': 8883} |
| `chromeOtherPssKb` | {'int': 8883} |
| `chromeProcesses` | {'int': 8883} |
| `chromeProfiles` | {'int': 8883} |
| `chromeRendererMaxPssKb` | {'int': 8883} |
| `chromeRendererPssKb` | {'int': 8883} |
| `chromeRenderers` | {'int': 8883} |
| `chromeTabs` | {'int': 8883} |
| `chromeTabsProbedProfiles` | {'int': 8883} |
| `chromeUtilityPssKb` | {'int': 8883} |
| `desktopPssKb` | {'int': 8883} |
| `hostPssKb` | {'int': 8883} |
| `kind` | {'str': 8883} |
| `memAvailableKb` | {'int': 8883} |
| `memTotalKb` | {'int': 8883} |
| `otherPssKb` | {'int': 8883} |
| `processes` | {'int': 8883} |
| `pssFallbackProcesses` | {'int': 8883} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 27} |
| `kind` | {'str': 27} |
| `source` | {'str': 27} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
