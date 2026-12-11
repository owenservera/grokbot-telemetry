# sandbox_telemetry_parse — 2026-12-11 02:35:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3989695 lines=8841
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8813 |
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
| `chromeBrowserPssKb` | {'int': 8813} |
| `chromeGpuPssKb` | {'int': 8813} |
| `chromeOtherPssKb` | {'int': 8813} |
| `chromeProcesses` | {'int': 8813} |
| `chromeProfiles` | {'int': 8813} |
| `chromeRendererMaxPssKb` | {'int': 8813} |
| `chromeRendererPssKb` | {'int': 8813} |
| `chromeRenderers` | {'int': 8813} |
| `chromeTabs` | {'int': 8813} |
| `chromeTabsProbedProfiles` | {'int': 8813} |
| `chromeUtilityPssKb` | {'int': 8813} |
| `desktopPssKb` | {'int': 8813} |
| `hostPssKb` | {'int': 8813} |
| `kind` | {'str': 8813} |
| `memAvailableKb` | {'int': 8813} |
| `memTotalKb` | {'int': 8813} |
| `otherPssKb` | {'int': 8813} |
| `processes` | {'int': 8813} |
| `pssFallbackProcesses` | {'int': 8813} |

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
