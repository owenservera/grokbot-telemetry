# sandbox_telemetry_parse — 2026-12-11 20:50:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4316760 lines=9702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9509 |
| `store_fuse_start` | 175 |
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
| `chromeBrowserPssKb` | {'int': 9509} |
| `chromeGpuPssKb` | {'int': 9509} |
| `chromeOtherPssKb` | {'int': 9509} |
| `chromeProcesses` | {'int': 9509} |
| `chromeProfiles` | {'int': 9509} |
| `chromeRendererMaxPssKb` | {'int': 9509} |
| `chromeRendererPssKb` | {'int': 9509} |
| `chromeRenderers` | {'int': 9509} |
| `chromeTabs` | {'int': 9509} |
| `chromeTabsProbedProfiles` | {'int': 9509} |
| `chromeUtilityPssKb` | {'int': 9509} |
| `desktopPssKb` | {'int': 9509} |
| `hostPssKb` | {'int': 9509} |
| `kind` | {'str': 9509} |
| `memAvailableKb` | {'int': 9509} |
| `memTotalKb` | {'int': 9509} |
| `otherPssKb` | {'int': 9509} |
| `processes` | {'int': 9509} |
| `pssFallbackProcesses` | {'int': 9509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 175} |
| `kind` | {'str': 175} |
| `source` | {'str': 175} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
