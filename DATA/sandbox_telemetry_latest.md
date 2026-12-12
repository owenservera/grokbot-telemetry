# sandbox_telemetry_parse — 2026-12-12 07:09:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4482924 lines=10158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9859 |
| `store_fuse_start` | 281 |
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
| `chromeBrowserPssKb` | {'int': 9859} |
| `chromeGpuPssKb` | {'int': 9859} |
| `chromeOtherPssKb` | {'int': 9859} |
| `chromeProcesses` | {'int': 9859} |
| `chromeProfiles` | {'int': 9859} |
| `chromeRendererMaxPssKb` | {'int': 9859} |
| `chromeRendererPssKb` | {'int': 9859} |
| `chromeRenderers` | {'int': 9859} |
| `chromeTabs` | {'int': 9859} |
| `chromeTabsProbedProfiles` | {'int': 9859} |
| `chromeUtilityPssKb` | {'int': 9859} |
| `desktopPssKb` | {'int': 9859} |
| `hostPssKb` | {'int': 9859} |
| `kind` | {'str': 9859} |
| `memAvailableKb` | {'int': 9859} |
| `memTotalKb` | {'int': 9859} |
| `otherPssKb` | {'int': 9859} |
| `processes` | {'int': 9859} |
| `pssFallbackProcesses` | {'int': 9859} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 281} |
| `kind` | {'str': 281} |
| `source` | {'str': 281} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
