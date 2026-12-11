# sandbox_telemetry_parse — 2026-12-11 04:09:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4017466 lines=8914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8872 |
| `store_fuse_start` | 24 |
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
| `chromeBrowserPssKb` | {'int': 8872} |
| `chromeGpuPssKb` | {'int': 8872} |
| `chromeOtherPssKb` | {'int': 8872} |
| `chromeProcesses` | {'int': 8872} |
| `chromeProfiles` | {'int': 8872} |
| `chromeRendererMaxPssKb` | {'int': 8872} |
| `chromeRendererPssKb` | {'int': 8872} |
| `chromeRenderers` | {'int': 8872} |
| `chromeTabs` | {'int': 8872} |
| `chromeTabsProbedProfiles` | {'int': 8872} |
| `chromeUtilityPssKb` | {'int': 8872} |
| `desktopPssKb` | {'int': 8872} |
| `hostPssKb` | {'int': 8872} |
| `kind` | {'str': 8872} |
| `memAvailableKb` | {'int': 8872} |
| `memTotalKb` | {'int': 8872} |
| `otherPssKb` | {'int': 8872} |
| `processes` | {'int': 8872} |
| `pssFallbackProcesses` | {'int': 8872} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 24} |
| `kind` | {'str': 24} |
| `source` | {'str': 24} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
