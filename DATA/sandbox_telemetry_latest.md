# sandbox_telemetry_parse — 2026-12-12 08:07:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4500019 lines=10205
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9895 |
| `store_fuse_start` | 292 |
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
| `chromeBrowserPssKb` | {'int': 9895} |
| `chromeGpuPssKb` | {'int': 9895} |
| `chromeOtherPssKb` | {'int': 9895} |
| `chromeProcesses` | {'int': 9895} |
| `chromeProfiles` | {'int': 9895} |
| `chromeRendererMaxPssKb` | {'int': 9895} |
| `chromeRendererPssKb` | {'int': 9895} |
| `chromeRenderers` | {'int': 9895} |
| `chromeTabs` | {'int': 9895} |
| `chromeTabsProbedProfiles` | {'int': 9895} |
| `chromeUtilityPssKb` | {'int': 9895} |
| `desktopPssKb` | {'int': 9895} |
| `hostPssKb` | {'int': 9895} |
| `kind` | {'str': 9895} |
| `memAvailableKb` | {'int': 9895} |
| `memTotalKb` | {'int': 9895} |
| `otherPssKb` | {'int': 9895} |
| `processes` | {'int': 9895} |
| `pssFallbackProcesses` | {'int': 9895} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 292} |
| `kind` | {'str': 292} |
| `source` | {'str': 292} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
