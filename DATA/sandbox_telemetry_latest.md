# sandbox_telemetry_parse — 2026-12-11 20:23:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4309679 lines=9683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9494 |
| `store_fuse_start` | 171 |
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
| `chromeBrowserPssKb` | {'int': 9494} |
| `chromeGpuPssKb` | {'int': 9494} |
| `chromeOtherPssKb` | {'int': 9494} |
| `chromeProcesses` | {'int': 9494} |
| `chromeProfiles` | {'int': 9494} |
| `chromeRendererMaxPssKb` | {'int': 9494} |
| `chromeRendererPssKb` | {'int': 9494} |
| `chromeRenderers` | {'int': 9494} |
| `chromeTabs` | {'int': 9494} |
| `chromeTabsProbedProfiles` | {'int': 9494} |
| `chromeUtilityPssKb` | {'int': 9494} |
| `desktopPssKb` | {'int': 9494} |
| `hostPssKb` | {'int': 9494} |
| `kind` | {'str': 9494} |
| `memAvailableKb` | {'int': 9494} |
| `memTotalKb` | {'int': 9494} |
| `otherPssKb` | {'int': 9494} |
| `processes` | {'int': 9494} |
| `pssFallbackProcesses` | {'int': 9494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 171} |
| `kind` | {'str': 171} |
| `source` | {'str': 171} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
