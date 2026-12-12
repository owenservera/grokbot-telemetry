# sandbox_telemetry_parse — 2026-12-12 15:04:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4625971 lines=10542
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10162 |
| `store_fuse_start` | 362 |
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
| `chromeBrowserPssKb` | {'int': 10162} |
| `chromeGpuPssKb` | {'int': 10162} |
| `chromeOtherPssKb` | {'int': 10162} |
| `chromeProcesses` | {'int': 10162} |
| `chromeProfiles` | {'int': 10162} |
| `chromeRendererMaxPssKb` | {'int': 10162} |
| `chromeRendererPssKb` | {'int': 10162} |
| `chromeRenderers` | {'int': 10162} |
| `chromeTabs` | {'int': 10162} |
| `chromeTabsProbedProfiles` | {'int': 10162} |
| `chromeUtilityPssKb` | {'int': 10162} |
| `desktopPssKb` | {'int': 10162} |
| `hostPssKb` | {'int': 10162} |
| `kind` | {'str': 10162} |
| `memAvailableKb` | {'int': 10162} |
| `memTotalKb` | {'int': 10162} |
| `otherPssKb` | {'int': 10162} |
| `processes` | {'int': 10162} |
| `pssFallbackProcesses` | {'int': 10162} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 362} |
| `kind` | {'str': 362} |
| `source` | {'str': 362} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
