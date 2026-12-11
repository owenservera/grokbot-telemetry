# sandbox_telemetry_parse — 2026-12-11 05:20:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4039688 lines=8974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8919 |
| `store_fuse_start` | 37 |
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
| `chromeBrowserPssKb` | {'int': 8919} |
| `chromeGpuPssKb` | {'int': 8919} |
| `chromeOtherPssKb` | {'int': 8919} |
| `chromeProcesses` | {'int': 8919} |
| `chromeProfiles` | {'int': 8919} |
| `chromeRendererMaxPssKb` | {'int': 8919} |
| `chromeRendererPssKb` | {'int': 8919} |
| `chromeRenderers` | {'int': 8919} |
| `chromeTabs` | {'int': 8919} |
| `chromeTabsProbedProfiles` | {'int': 8919} |
| `chromeUtilityPssKb` | {'int': 8919} |
| `desktopPssKb` | {'int': 8919} |
| `hostPssKb` | {'int': 8919} |
| `kind` | {'str': 8919} |
| `memAvailableKb` | {'int': 8919} |
| `memTotalKb` | {'int': 8919} |
| `otherPssKb` | {'int': 8919} |
| `processes` | {'int': 8919} |
| `pssFallbackProcesses` | {'int': 8919} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 37} |
| `kind` | {'str': 37} |
| `source` | {'str': 37} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
