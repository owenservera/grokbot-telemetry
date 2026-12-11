# sandbox_telemetry_parse — 2026-12-11 02:40:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3991960 lines=8846
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8818 |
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
| `chromeBrowserPssKb` | {'int': 8818} |
| `chromeGpuPssKb` | {'int': 8818} |
| `chromeOtherPssKb` | {'int': 8818} |
| `chromeProcesses` | {'int': 8818} |
| `chromeProfiles` | {'int': 8818} |
| `chromeRendererMaxPssKb` | {'int': 8818} |
| `chromeRendererPssKb` | {'int': 8818} |
| `chromeRenderers` | {'int': 8818} |
| `chromeTabs` | {'int': 8818} |
| `chromeTabsProbedProfiles` | {'int': 8818} |
| `chromeUtilityPssKb` | {'int': 8818} |
| `desktopPssKb` | {'int': 8818} |
| `hostPssKb` | {'int': 8818} |
| `kind` | {'str': 8818} |
| `memAvailableKb` | {'int': 8818} |
| `memTotalKb` | {'int': 8818} |
| `otherPssKb` | {'int': 8818} |
| `processes` | {'int': 8818} |
| `pssFallbackProcesses` | {'int': 8818} |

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
