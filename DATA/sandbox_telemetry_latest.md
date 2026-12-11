# sandbox_telemetry_parse — 2026-12-11 02:42:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3992413 lines=8847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8819 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 10 |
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
| `chromeBrowserPssKb` | {'int': 8819} |
| `chromeGpuPssKb` | {'int': 8819} |
| `chromeOtherPssKb` | {'int': 8819} |
| `chromeProcesses` | {'int': 8819} |
| `chromeProfiles` | {'int': 8819} |
| `chromeRendererMaxPssKb` | {'int': 8819} |
| `chromeRendererPssKb` | {'int': 8819} |
| `chromeRenderers` | {'int': 8819} |
| `chromeTabs` | {'int': 8819} |
| `chromeTabsProbedProfiles` | {'int': 8819} |
| `chromeUtilityPssKb` | {'int': 8819} |
| `desktopPssKb` | {'int': 8819} |
| `hostPssKb` | {'int': 8819} |
| `kind` | {'str': 8819} |
| `memAvailableKb` | {'int': 8819} |
| `memTotalKb` | {'int': 8819} |
| `otherPssKb` | {'int': 8819} |
| `processes` | {'int': 8819} |
| `pssFallbackProcesses` | {'int': 8819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 10} |
| `kind` | {'str': 10} |
| `source` | {'str': 10} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
