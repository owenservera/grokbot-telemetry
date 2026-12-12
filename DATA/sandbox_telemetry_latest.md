# sandbox_telemetry_parse — 2026-12-12 04:02:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4432147 lines=10019
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9752 |
| `store_fuse_start` | 249 |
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
| `chromeBrowserPssKb` | {'int': 9752} |
| `chromeGpuPssKb` | {'int': 9752} |
| `chromeOtherPssKb` | {'int': 9752} |
| `chromeProcesses` | {'int': 9752} |
| `chromeProfiles` | {'int': 9752} |
| `chromeRendererMaxPssKb` | {'int': 9752} |
| `chromeRendererPssKb` | {'int': 9752} |
| `chromeRenderers` | {'int': 9752} |
| `chromeTabs` | {'int': 9752} |
| `chromeTabsProbedProfiles` | {'int': 9752} |
| `chromeUtilityPssKb` | {'int': 9752} |
| `desktopPssKb` | {'int': 9752} |
| `hostPssKb` | {'int': 9752} |
| `kind` | {'str': 9752} |
| `memAvailableKb` | {'int': 9752} |
| `memTotalKb` | {'int': 9752} |
| `otherPssKb` | {'int': 9752} |
| `processes` | {'int': 9752} |
| `pssFallbackProcesses` | {'int': 9752} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 249} |
| `kind` | {'str': 249} |
| `source` | {'str': 249} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
