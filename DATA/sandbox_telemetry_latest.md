# sandbox_telemetry_parse — 2026-12-12 09:06:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4519079 lines=10253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9936 |
| `store_fuse_start` | 299 |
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
| `chromeBrowserPssKb` | {'int': 9936} |
| `chromeGpuPssKb` | {'int': 9936} |
| `chromeOtherPssKb` | {'int': 9936} |
| `chromeProcesses` | {'int': 9936} |
| `chromeProfiles` | {'int': 9936} |
| `chromeRendererMaxPssKb` | {'int': 9936} |
| `chromeRendererPssKb` | {'int': 9936} |
| `chromeRenderers` | {'int': 9936} |
| `chromeTabs` | {'int': 9936} |
| `chromeTabsProbedProfiles` | {'int': 9936} |
| `chromeUtilityPssKb` | {'int': 9936} |
| `desktopPssKb` | {'int': 9936} |
| `hostPssKb` | {'int': 9936} |
| `kind` | {'str': 9936} |
| `memAvailableKb` | {'int': 9936} |
| `memTotalKb` | {'int': 9936} |
| `otherPssKb` | {'int': 9936} |
| `processes` | {'int': 9936} |
| `pssFallbackProcesses` | {'int': 9936} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 299} |
| `kind` | {'str': 299} |
| `source` | {'str': 299} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
