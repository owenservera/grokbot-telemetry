# sandbox_telemetry_parse — 2026-12-12 09:36:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4528716 lines=10281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9956 |
| `store_fuse_start` | 307 |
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
| `chromeBrowserPssKb` | {'int': 9956} |
| `chromeGpuPssKb` | {'int': 9956} |
| `chromeOtherPssKb` | {'int': 9956} |
| `chromeProcesses` | {'int': 9956} |
| `chromeProfiles` | {'int': 9956} |
| `chromeRendererMaxPssKb` | {'int': 9956} |
| `chromeRendererPssKb` | {'int': 9956} |
| `chromeRenderers` | {'int': 9956} |
| `chromeTabs` | {'int': 9956} |
| `chromeTabsProbedProfiles` | {'int': 9956} |
| `chromeUtilityPssKb` | {'int': 9956} |
| `desktopPssKb` | {'int': 9956} |
| `hostPssKb` | {'int': 9956} |
| `kind` | {'str': 9956} |
| `memAvailableKb` | {'int': 9956} |
| `memTotalKb` | {'int': 9956} |
| `otherPssKb` | {'int': 9956} |
| `processes` | {'int': 9956} |
| `pssFallbackProcesses` | {'int': 9956} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 307} |
| `kind` | {'str': 307} |
| `source` | {'str': 307} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
