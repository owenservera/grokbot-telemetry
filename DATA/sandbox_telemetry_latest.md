# sandbox_telemetry_parse — 2026-12-11 19:49:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4299811 lines=9657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9473 |
| `store_fuse_start` | 166 |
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
| `chromeBrowserPssKb` | {'int': 9473} |
| `chromeGpuPssKb` | {'int': 9473} |
| `chromeOtherPssKb` | {'int': 9473} |
| `chromeProcesses` | {'int': 9473} |
| `chromeProfiles` | {'int': 9473} |
| `chromeRendererMaxPssKb` | {'int': 9473} |
| `chromeRendererPssKb` | {'int': 9473} |
| `chromeRenderers` | {'int': 9473} |
| `chromeTabs` | {'int': 9473} |
| `chromeTabsProbedProfiles` | {'int': 9473} |
| `chromeUtilityPssKb` | {'int': 9473} |
| `desktopPssKb` | {'int': 9473} |
| `hostPssKb` | {'int': 9473} |
| `kind` | {'str': 9473} |
| `memAvailableKb` | {'int': 9473} |
| `memTotalKb` | {'int': 9473} |
| `otherPssKb` | {'int': 9473} |
| `processes` | {'int': 9473} |
| `pssFallbackProcesses` | {'int': 9473} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 166} |
| `kind` | {'str': 166} |
| `source` | {'str': 166} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
