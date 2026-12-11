# sandbox_telemetry_parse — 2026-12-11 13:56:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4190658 lines=9373
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9240 |
| `store_fuse_start` | 115 |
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
| `chromeBrowserPssKb` | {'int': 9240} |
| `chromeGpuPssKb` | {'int': 9240} |
| `chromeOtherPssKb` | {'int': 9240} |
| `chromeProcesses` | {'int': 9240} |
| `chromeProfiles` | {'int': 9240} |
| `chromeRendererMaxPssKb` | {'int': 9240} |
| `chromeRendererPssKb` | {'int': 9240} |
| `chromeRenderers` | {'int': 9240} |
| `chromeTabs` | {'int': 9240} |
| `chromeTabsProbedProfiles` | {'int': 9240} |
| `chromeUtilityPssKb` | {'int': 9240} |
| `desktopPssKb` | {'int': 9240} |
| `hostPssKb` | {'int': 9240} |
| `kind` | {'str': 9240} |
| `memAvailableKb` | {'int': 9240} |
| `memTotalKb` | {'int': 9240} |
| `otherPssKb` | {'int': 9240} |
| `processes` | {'int': 9240} |
| `pssFallbackProcesses` | {'int': 9240} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 115} |
| `kind` | {'str': 115} |
| `source` | {'str': 115} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
