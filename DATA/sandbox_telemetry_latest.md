# sandbox_telemetry_parse — 2026-12-11 02:01:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3980558 lines=8815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8794 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `store_fuse_start` | 3 |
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
| `chromeBrowserPssKb` | {'int': 8794} |
| `chromeGpuPssKb` | {'int': 8794} |
| `chromeOtherPssKb` | {'int': 8794} |
| `chromeProcesses` | {'int': 8794} |
| `chromeProfiles` | {'int': 8794} |
| `chromeRendererMaxPssKb` | {'int': 8794} |
| `chromeRendererPssKb` | {'int': 8794} |
| `chromeRenderers` | {'int': 8794} |
| `chromeTabs` | {'int': 8794} |
| `chromeTabsProbedProfiles` | {'int': 8794} |
| `chromeUtilityPssKb` | {'int': 8794} |
| `desktopPssKb` | {'int': 8794} |
| `hostPssKb` | {'int': 8794} |
| `kind` | {'str': 8794} |
| `memAvailableKb` | {'int': 8794} |
| `memTotalKb` | {'int': 8794} |
| `otherPssKb` | {'int': 8794} |
| `processes` | {'int': 8794} |
| `pssFallbackProcesses` | {'int': 8794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 3} |
| `kind` | {'str': 3} |
| `source` | {'str': 3} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
