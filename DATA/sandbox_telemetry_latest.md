# sandbox_telemetry_parse — 2026-12-11 02:51:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3995659 lines=8855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8826 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 11 |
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
| `chromeBrowserPssKb` | {'int': 8826} |
| `chromeGpuPssKb` | {'int': 8826} |
| `chromeOtherPssKb` | {'int': 8826} |
| `chromeProcesses` | {'int': 8826} |
| `chromeProfiles` | {'int': 8826} |
| `chromeRendererMaxPssKb` | {'int': 8826} |
| `chromeRendererPssKb` | {'int': 8826} |
| `chromeRenderers` | {'int': 8826} |
| `chromeTabs` | {'int': 8826} |
| `chromeTabsProbedProfiles` | {'int': 8826} |
| `chromeUtilityPssKb` | {'int': 8826} |
| `desktopPssKb` | {'int': 8826} |
| `hostPssKb` | {'int': 8826} |
| `kind` | {'str': 8826} |
| `memAvailableKb` | {'int': 8826} |
| `memTotalKb` | {'int': 8826} |
| `otherPssKb` | {'int': 8826} |
| `processes` | {'int': 8826} |
| `pssFallbackProcesses` | {'int': 8826} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 11} |
| `kind` | {'str': 11} |
| `source` | {'str': 11} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
