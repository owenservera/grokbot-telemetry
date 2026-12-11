# sandbox_telemetry_parse — 2026-12-11 15:55:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4229964 lines=9470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9325 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 9325} |
| `chromeGpuPssKb` | {'int': 9325} |
| `chromeOtherPssKb` | {'int': 9325} |
| `chromeProcesses` | {'int': 9325} |
| `chromeProfiles` | {'int': 9325} |
| `chromeRendererMaxPssKb` | {'int': 9325} |
| `chromeRendererPssKb` | {'int': 9325} |
| `chromeRenderers` | {'int': 9325} |
| `chromeTabs` | {'int': 9325} |
| `chromeTabsProbedProfiles` | {'int': 9325} |
| `chromeUtilityPssKb` | {'int': 9325} |
| `desktopPssKb` | {'int': 9325} |
| `hostPssKb` | {'int': 9325} |
| `kind` | {'str': 9325} |
| `memAvailableKb` | {'int': 9325} |
| `memTotalKb` | {'int': 9325} |
| `otherPssKb` | {'int': 9325} |
| `processes` | {'int': 9325} |
| `pssFallbackProcesses` | {'int': 9325} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
