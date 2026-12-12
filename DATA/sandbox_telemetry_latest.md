# sandbox_telemetry_parse — 2026-12-12 09:29:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4526761 lines=10275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9952 |
| `store_fuse_start` | 305 |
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
| `chromeBrowserPssKb` | {'int': 9952} |
| `chromeGpuPssKb` | {'int': 9952} |
| `chromeOtherPssKb` | {'int': 9952} |
| `chromeProcesses` | {'int': 9952} |
| `chromeProfiles` | {'int': 9952} |
| `chromeRendererMaxPssKb` | {'int': 9952} |
| `chromeRendererPssKb` | {'int': 9952} |
| `chromeRenderers` | {'int': 9952} |
| `chromeTabs` | {'int': 9952} |
| `chromeTabsProbedProfiles` | {'int': 9952} |
| `chromeUtilityPssKb` | {'int': 9952} |
| `desktopPssKb` | {'int': 9952} |
| `hostPssKb` | {'int': 9952} |
| `kind` | {'str': 9952} |
| `memAvailableKb` | {'int': 9952} |
| `memTotalKb` | {'int': 9952} |
| `otherPssKb` | {'int': 9952} |
| `processes` | {'int': 9952} |
| `pssFallbackProcesses` | {'int': 9952} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 305} |
| `kind` | {'str': 305} |
| `source` | {'str': 305} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
