# sandbox_telemetry_parse — 2026-12-11 04:18:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4020330 lines=8922
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8878 |
| `store_fuse_start` | 26 |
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
| `chromeBrowserPssKb` | {'int': 8878} |
| `chromeGpuPssKb` | {'int': 8878} |
| `chromeOtherPssKb` | {'int': 8878} |
| `chromeProcesses` | {'int': 8878} |
| `chromeProfiles` | {'int': 8878} |
| `chromeRendererMaxPssKb` | {'int': 8878} |
| `chromeRendererPssKb` | {'int': 8878} |
| `chromeRenderers` | {'int': 8878} |
| `chromeTabs` | {'int': 8878} |
| `chromeTabsProbedProfiles` | {'int': 8878} |
| `chromeUtilityPssKb` | {'int': 8878} |
| `desktopPssKb` | {'int': 8878} |
| `hostPssKb` | {'int': 8878} |
| `kind` | {'str': 8878} |
| `memAvailableKb` | {'int': 8878} |
| `memTotalKb` | {'int': 8878} |
| `otherPssKb` | {'int': 8878} |
| `processes` | {'int': 8878} |
| `pssFallbackProcesses` | {'int': 8878} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 26} |
| `kind` | {'str': 26} |
| `source` | {'str': 26} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
