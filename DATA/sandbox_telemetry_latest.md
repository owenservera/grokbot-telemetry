# sandbox_telemetry_parse — 2026-12-12 01:17:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4389296 lines=9900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9662 |
| `store_fuse_start` | 220 |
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
| `chromeBrowserPssKb` | {'int': 9662} |
| `chromeGpuPssKb` | {'int': 9662} |
| `chromeOtherPssKb` | {'int': 9662} |
| `chromeProcesses` | {'int': 9662} |
| `chromeProfiles` | {'int': 9662} |
| `chromeRendererMaxPssKb` | {'int': 9662} |
| `chromeRendererPssKb` | {'int': 9662} |
| `chromeRenderers` | {'int': 9662} |
| `chromeTabs` | {'int': 9662} |
| `chromeTabsProbedProfiles` | {'int': 9662} |
| `chromeUtilityPssKb` | {'int': 9662} |
| `desktopPssKb` | {'int': 9662} |
| `hostPssKb` | {'int': 9662} |
| `kind` | {'str': 9662} |
| `memAvailableKb` | {'int': 9662} |
| `memTotalKb` | {'int': 9662} |
| `otherPssKb` | {'int': 9662} |
| `processes` | {'int': 9662} |
| `pssFallbackProcesses` | {'int': 9662} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 220} |
| `kind` | {'str': 220} |
| `source` | {'str': 220} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
