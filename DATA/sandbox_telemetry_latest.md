# sandbox_telemetry_parse — 2026-12-11 09:14:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4108011 lines=9156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9064 |
| `store_fuse_start` | 74 |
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
| `chromeBrowserPssKb` | {'int': 9064} |
| `chromeGpuPssKb` | {'int': 9064} |
| `chromeOtherPssKb` | {'int': 9064} |
| `chromeProcesses` | {'int': 9064} |
| `chromeProfiles` | {'int': 9064} |
| `chromeRendererMaxPssKb` | {'int': 9064} |
| `chromeRendererPssKb` | {'int': 9064} |
| `chromeRenderers` | {'int': 9064} |
| `chromeTabs` | {'int': 9064} |
| `chromeTabsProbedProfiles` | {'int': 9064} |
| `chromeUtilityPssKb` | {'int': 9064} |
| `desktopPssKb` | {'int': 9064} |
| `hostPssKb` | {'int': 9064} |
| `kind` | {'str': 9064} |
| `memAvailableKb` | {'int': 9064} |
| `memTotalKb` | {'int': 9064} |
| `otherPssKb` | {'int': 9064} |
| `processes` | {'int': 9064} |
| `pssFallbackProcesses` | {'int': 9064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 74} |
| `kind` | {'str': 74} |
| `source` | {'str': 74} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
