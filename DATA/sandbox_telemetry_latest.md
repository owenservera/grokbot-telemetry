# sandbox_telemetry_parse — 2026-12-12 06:02:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4464169 lines=10109
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9819 |
| `store_fuse_start` | 272 |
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
| `chromeBrowserPssKb` | {'int': 9819} |
| `chromeGpuPssKb` | {'int': 9819} |
| `chromeOtherPssKb` | {'int': 9819} |
| `chromeProcesses` | {'int': 9819} |
| `chromeProfiles` | {'int': 9819} |
| `chromeRendererMaxPssKb` | {'int': 9819} |
| `chromeRendererPssKb` | {'int': 9819} |
| `chromeRenderers` | {'int': 9819} |
| `chromeTabs` | {'int': 9819} |
| `chromeTabsProbedProfiles` | {'int': 9819} |
| `chromeUtilityPssKb` | {'int': 9819} |
| `desktopPssKb` | {'int': 9819} |
| `hostPssKb` | {'int': 9819} |
| `kind` | {'str': 9819} |
| `memAvailableKb` | {'int': 9819} |
| `memTotalKb` | {'int': 9819} |
| `otherPssKb` | {'int': 9819} |
| `processes` | {'int': 9819} |
| `pssFallbackProcesses` | {'int': 9819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 272} |
| `kind` | {'str': 272} |
| `source` | {'str': 272} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
