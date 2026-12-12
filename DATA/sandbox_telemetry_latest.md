# sandbox_telemetry_parse — 2026-12-12 10:37:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4545364 lines=10327
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9991 |
| `store_fuse_start` | 318 |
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
| `chromeBrowserPssKb` | {'int': 9991} |
| `chromeGpuPssKb` | {'int': 9991} |
| `chromeOtherPssKb` | {'int': 9991} |
| `chromeProcesses` | {'int': 9991} |
| `chromeProfiles` | {'int': 9991} |
| `chromeRendererMaxPssKb` | {'int': 9991} |
| `chromeRendererPssKb` | {'int': 9991} |
| `chromeRenderers` | {'int': 9991} |
| `chromeTabs` | {'int': 9991} |
| `chromeTabsProbedProfiles` | {'int': 9991} |
| `chromeUtilityPssKb` | {'int': 9991} |
| `desktopPssKb` | {'int': 9991} |
| `hostPssKb` | {'int': 9991} |
| `kind` | {'str': 9991} |
| `memAvailableKb` | {'int': 9991} |
| `memTotalKb` | {'int': 9991} |
| `otherPssKb` | {'int': 9991} |
| `processes` | {'int': 9991} |
| `pssFallbackProcesses` | {'int': 9991} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 318} |
| `kind` | {'str': 318} |
| `source` | {'str': 318} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
