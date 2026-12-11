# sandbox_telemetry_parse — 2026-12-11 20:55:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4319020 lines=9707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9514 |
| `store_fuse_start` | 175 |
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
| `chromeBrowserPssKb` | {'int': 9514} |
| `chromeGpuPssKb` | {'int': 9514} |
| `chromeOtherPssKb` | {'int': 9514} |
| `chromeProcesses` | {'int': 9514} |
| `chromeProfiles` | {'int': 9514} |
| `chromeRendererMaxPssKb` | {'int': 9514} |
| `chromeRendererPssKb` | {'int': 9514} |
| `chromeRenderers` | {'int': 9514} |
| `chromeTabs` | {'int': 9514} |
| `chromeTabsProbedProfiles` | {'int': 9514} |
| `chromeUtilityPssKb` | {'int': 9514} |
| `desktopPssKb` | {'int': 9514} |
| `hostPssKb` | {'int': 9514} |
| `kind` | {'str': 9514} |
| `memAvailableKb` | {'int': 9514} |
| `memTotalKb` | {'int': 9514} |
| `otherPssKb` | {'int': 9514} |
| `processes` | {'int': 9514} |
| `pssFallbackProcesses` | {'int': 9514} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 175} |
| `kind` | {'str': 175} |
| `source` | {'str': 175} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
