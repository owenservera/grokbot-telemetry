# sandbox_telemetry_parse — 2026-12-11 05:54:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4048729 lines=8999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8938 |
| `store_fuse_start` | 43 |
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
| `chromeBrowserPssKb` | {'int': 8938} |
| `chromeGpuPssKb` | {'int': 8938} |
| `chromeOtherPssKb` | {'int': 8938} |
| `chromeProcesses` | {'int': 8938} |
| `chromeProfiles` | {'int': 8938} |
| `chromeRendererMaxPssKb` | {'int': 8938} |
| `chromeRendererPssKb` | {'int': 8938} |
| `chromeRenderers` | {'int': 8938} |
| `chromeTabs` | {'int': 8938} |
| `chromeTabsProbedProfiles` | {'int': 8938} |
| `chromeUtilityPssKb` | {'int': 8938} |
| `desktopPssKb` | {'int': 8938} |
| `hostPssKb` | {'int': 8938} |
| `kind` | {'str': 8938} |
| `memAvailableKb` | {'int': 8938} |
| `memTotalKb` | {'int': 8938} |
| `otherPssKb` | {'int': 8938} |
| `processes` | {'int': 8938} |
| `pssFallbackProcesses` | {'int': 8938} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 43} |
| `kind` | {'str': 43} |
| `source` | {'str': 43} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
