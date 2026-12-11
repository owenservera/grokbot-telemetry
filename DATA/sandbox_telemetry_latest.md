# sandbox_telemetry_parse — 2026-12-11 02:25:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3986826 lines=8833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8807 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 8 |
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
| `chromeBrowserPssKb` | {'int': 8807} |
| `chromeGpuPssKb` | {'int': 8807} |
| `chromeOtherPssKb` | {'int': 8807} |
| `chromeProcesses` | {'int': 8807} |
| `chromeProfiles` | {'int': 8807} |
| `chromeRendererMaxPssKb` | {'int': 8807} |
| `chromeRendererPssKb` | {'int': 8807} |
| `chromeRenderers` | {'int': 8807} |
| `chromeTabs` | {'int': 8807} |
| `chromeTabsProbedProfiles` | {'int': 8807} |
| `chromeUtilityPssKb` | {'int': 8807} |
| `desktopPssKb` | {'int': 8807} |
| `hostPssKb` | {'int': 8807} |
| `kind` | {'str': 8807} |
| `memAvailableKb` | {'int': 8807} |
| `memTotalKb` | {'int': 8807} |
| `otherPssKb` | {'int': 8807} |
| `processes` | {'int': 8807} |
| `pssFallbackProcesses` | {'int': 8807} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 8} |
| `kind` | {'str': 8} |
| `source` | {'str': 8} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
