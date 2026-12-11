# sandbox_telemetry_parse — 2026-12-11 21:18:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4326552 lines=9727
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9530 |
| `store_fuse_start` | 179 |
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
| `chromeBrowserPssKb` | {'int': 9530} |
| `chromeGpuPssKb` | {'int': 9530} |
| `chromeOtherPssKb` | {'int': 9530} |
| `chromeProcesses` | {'int': 9530} |
| `chromeProfiles` | {'int': 9530} |
| `chromeRendererMaxPssKb` | {'int': 9530} |
| `chromeRendererPssKb` | {'int': 9530} |
| `chromeRenderers` | {'int': 9530} |
| `chromeTabs` | {'int': 9530} |
| `chromeTabsProbedProfiles` | {'int': 9530} |
| `chromeUtilityPssKb` | {'int': 9530} |
| `desktopPssKb` | {'int': 9530} |
| `hostPssKb` | {'int': 9530} |
| `kind` | {'str': 9530} |
| `memAvailableKb` | {'int': 9530} |
| `memTotalKb` | {'int': 9530} |
| `otherPssKb` | {'int': 9530} |
| `processes` | {'int': 9530} |
| `pssFallbackProcesses` | {'int': 9530} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 179} |
| `kind` | {'str': 179} |
| `source` | {'str': 179} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
