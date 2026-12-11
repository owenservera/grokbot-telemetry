# sandbox_telemetry_parse — 2026-12-11 19:27:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4292811 lines=9639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9458 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 9458} |
| `chromeGpuPssKb` | {'int': 9458} |
| `chromeOtherPssKb` | {'int': 9458} |
| `chromeProcesses` | {'int': 9458} |
| `chromeProfiles` | {'int': 9458} |
| `chromeRendererMaxPssKb` | {'int': 9458} |
| `chromeRendererPssKb` | {'int': 9458} |
| `chromeRenderers` | {'int': 9458} |
| `chromeTabs` | {'int': 9458} |
| `chromeTabsProbedProfiles` | {'int': 9458} |
| `chromeUtilityPssKb` | {'int': 9458} |
| `desktopPssKb` | {'int': 9458} |
| `hostPssKb` | {'int': 9458} |
| `kind` | {'str': 9458} |
| `memAvailableKb` | {'int': 9458} |
| `memTotalKb` | {'int': 9458} |
| `otherPssKb` | {'int': 9458} |
| `processes` | {'int': 9458} |
| `pssFallbackProcesses` | {'int': 9458} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
