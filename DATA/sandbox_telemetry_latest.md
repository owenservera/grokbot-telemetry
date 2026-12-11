# sandbox_telemetry_parse — 2026-12-11 08:28:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4095578 lines=9121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9038 |
| `store_fuse_start` | 65 |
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
| `chromeBrowserPssKb` | {'int': 9038} |
| `chromeGpuPssKb` | {'int': 9038} |
| `chromeOtherPssKb` | {'int': 9038} |
| `chromeProcesses` | {'int': 9038} |
| `chromeProfiles` | {'int': 9038} |
| `chromeRendererMaxPssKb` | {'int': 9038} |
| `chromeRendererPssKb` | {'int': 9038} |
| `chromeRenderers` | {'int': 9038} |
| `chromeTabs` | {'int': 9038} |
| `chromeTabsProbedProfiles` | {'int': 9038} |
| `chromeUtilityPssKb` | {'int': 9038} |
| `desktopPssKb` | {'int': 9038} |
| `hostPssKb` | {'int': 9038} |
| `kind` | {'str': 9038} |
| `memAvailableKb` | {'int': 9038} |
| `memTotalKb` | {'int': 9038} |
| `otherPssKb` | {'int': 9038} |
| `processes` | {'int': 9038} |
| `pssFallbackProcesses` | {'int': 9038} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 65} |
| `kind` | {'str': 65} |
| `source` | {'str': 65} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
