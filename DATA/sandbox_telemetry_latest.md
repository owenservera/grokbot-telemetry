# sandbox_telemetry_parse — 2026-12-12 09:21:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4523899 lines=10267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9946 |
| `store_fuse_start` | 303 |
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
| `chromeBrowserPssKb` | {'int': 9946} |
| `chromeGpuPssKb` | {'int': 9946} |
| `chromeOtherPssKb` | {'int': 9946} |
| `chromeProcesses` | {'int': 9946} |
| `chromeProfiles` | {'int': 9946} |
| `chromeRendererMaxPssKb` | {'int': 9946} |
| `chromeRendererPssKb` | {'int': 9946} |
| `chromeRenderers` | {'int': 9946} |
| `chromeTabs` | {'int': 9946} |
| `chromeTabsProbedProfiles` | {'int': 9946} |
| `chromeUtilityPssKb` | {'int': 9946} |
| `desktopPssKb` | {'int': 9946} |
| `hostPssKb` | {'int': 9946} |
| `kind` | {'str': 9946} |
| `memAvailableKb` | {'int': 9946} |
| `memTotalKb` | {'int': 9946} |
| `otherPssKb` | {'int': 9946} |
| `processes` | {'int': 9946} |
| `pssFallbackProcesses` | {'int': 9946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 303} |
| `kind` | {'str': 303} |
| `source` | {'str': 303} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
