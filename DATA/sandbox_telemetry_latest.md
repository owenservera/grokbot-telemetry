# sandbox_telemetry_parse — 2026-12-12 15:21:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4630794 lines=10556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10172 |
| `store_fuse_start` | 366 |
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
| `chromeBrowserPssKb` | {'int': 10172} |
| `chromeGpuPssKb` | {'int': 10172} |
| `chromeOtherPssKb` | {'int': 10172} |
| `chromeProcesses` | {'int': 10172} |
| `chromeProfiles` | {'int': 10172} |
| `chromeRendererMaxPssKb` | {'int': 10172} |
| `chromeRendererPssKb` | {'int': 10172} |
| `chromeRenderers` | {'int': 10172} |
| `chromeTabs` | {'int': 10172} |
| `chromeTabsProbedProfiles` | {'int': 10172} |
| `chromeUtilityPssKb` | {'int': 10172} |
| `desktopPssKb` | {'int': 10172} |
| `hostPssKb` | {'int': 10172} |
| `kind` | {'str': 10172} |
| `memAvailableKb` | {'int': 10172} |
| `memTotalKb` | {'int': 10172} |
| `otherPssKb` | {'int': 10172} |
| `processes` | {'int': 10172} |
| `pssFallbackProcesses` | {'int': 10172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 366} |
| `kind` | {'str': 366} |
| `source` | {'str': 366} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
