# sandbox_telemetry_parse — 2026-12-11 03:20:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4003663 lines=8876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8843 |
| `store_fuse_start` | 15 |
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
| `chromeBrowserPssKb` | {'int': 8843} |
| `chromeGpuPssKb` | {'int': 8843} |
| `chromeOtherPssKb` | {'int': 8843} |
| `chromeProcesses` | {'int': 8843} |
| `chromeProfiles` | {'int': 8843} |
| `chromeRendererMaxPssKb` | {'int': 8843} |
| `chromeRendererPssKb` | {'int': 8843} |
| `chromeRenderers` | {'int': 8843} |
| `chromeTabs` | {'int': 8843} |
| `chromeTabsProbedProfiles` | {'int': 8843} |
| `chromeUtilityPssKb` | {'int': 8843} |
| `desktopPssKb` | {'int': 8843} |
| `hostPssKb` | {'int': 8843} |
| `kind` | {'str': 8843} |
| `memAvailableKb` | {'int': 8843} |
| `memTotalKb` | {'int': 8843} |
| `otherPssKb` | {'int': 8843} |
| `processes` | {'int': 8843} |
| `pssFallbackProcesses` | {'int': 8843} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 15} |
| `kind` | {'str': 15} |
| `source` | {'str': 15} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
