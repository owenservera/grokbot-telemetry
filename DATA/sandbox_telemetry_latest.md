# sandbox_telemetry_parse — 2026-12-11 14:02:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4192992 lines=9379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9245 |
| `store_fuse_start` | 116 |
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
| `chromeBrowserPssKb` | {'int': 9245} |
| `chromeGpuPssKb` | {'int': 9245} |
| `chromeOtherPssKb` | {'int': 9245} |
| `chromeProcesses` | {'int': 9245} |
| `chromeProfiles` | {'int': 9245} |
| `chromeRendererMaxPssKb` | {'int': 9245} |
| `chromeRendererPssKb` | {'int': 9245} |
| `chromeRenderers` | {'int': 9245} |
| `chromeTabs` | {'int': 9245} |
| `chromeTabsProbedProfiles` | {'int': 9245} |
| `chromeUtilityPssKb` | {'int': 9245} |
| `desktopPssKb` | {'int': 9245} |
| `hostPssKb` | {'int': 9245} |
| `kind` | {'str': 9245} |
| `memAvailableKb` | {'int': 9245} |
| `memTotalKb` | {'int': 9245} |
| `otherPssKb` | {'int': 9245} |
| `processes` | {'int': 9245} |
| `pssFallbackProcesses` | {'int': 9245} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 116} |
| `kind` | {'str': 116} |
| `source` | {'str': 116} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
