# sandbox_telemetry_parse — 2026-12-11 01:56:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3979124 lines=8811
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8791 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `store_fuse_start` | 2 |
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
| `chromeBrowserPssKb` | {'int': 8791} |
| `chromeGpuPssKb` | {'int': 8791} |
| `chromeOtherPssKb` | {'int': 8791} |
| `chromeProcesses` | {'int': 8791} |
| `chromeProfiles` | {'int': 8791} |
| `chromeRendererMaxPssKb` | {'int': 8791} |
| `chromeRendererPssKb` | {'int': 8791} |
| `chromeRenderers` | {'int': 8791} |
| `chromeTabs` | {'int': 8791} |
| `chromeTabsProbedProfiles` | {'int': 8791} |
| `chromeUtilityPssKb` | {'int': 8791} |
| `desktopPssKb` | {'int': 8791} |
| `hostPssKb` | {'int': 8791} |
| `kind` | {'str': 8791} |
| `memAvailableKb` | {'int': 8791} |
| `memTotalKb` | {'int': 8791} |
| `otherPssKb` | {'int': 8791} |
| `processes` | {'int': 8791} |
| `pssFallbackProcesses` | {'int': 8791} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 2} |
| `kind` | {'str': 2} |
| `source` | {'str': 2} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
