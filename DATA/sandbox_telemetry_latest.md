# sandbox_telemetry_parse — 2026-12-12 10:05:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4535950 lines=10302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9971 |
| `store_fuse_start` | 313 |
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
| `chromeBrowserPssKb` | {'int': 9971} |
| `chromeGpuPssKb` | {'int': 9971} |
| `chromeOtherPssKb` | {'int': 9971} |
| `chromeProcesses` | {'int': 9971} |
| `chromeProfiles` | {'int': 9971} |
| `chromeRendererMaxPssKb` | {'int': 9971} |
| `chromeRendererPssKb` | {'int': 9971} |
| `chromeRenderers` | {'int': 9971} |
| `chromeTabs` | {'int': 9971} |
| `chromeTabsProbedProfiles` | {'int': 9971} |
| `chromeUtilityPssKb` | {'int': 9971} |
| `desktopPssKb` | {'int': 9971} |
| `hostPssKb` | {'int': 9971} |
| `kind` | {'str': 9971} |
| `memAvailableKb` | {'int': 9971} |
| `memTotalKb` | {'int': 9971} |
| `otherPssKb` | {'int': 9971} |
| `processes` | {'int': 9971} |
| `pssFallbackProcesses` | {'int': 9971} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 313} |
| `kind` | {'str': 313} |
| `source` | {'str': 313} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
