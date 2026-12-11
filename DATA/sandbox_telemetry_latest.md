# sandbox_telemetry_parse — 2026-12-11 05:36:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4044434 lines=8987
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8929 |
| `store_fuse_start` | 40 |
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
| `chromeBrowserPssKb` | {'int': 8929} |
| `chromeGpuPssKb` | {'int': 8929} |
| `chromeOtherPssKb` | {'int': 8929} |
| `chromeProcesses` | {'int': 8929} |
| `chromeProfiles` | {'int': 8929} |
| `chromeRendererMaxPssKb` | {'int': 8929} |
| `chromeRendererPssKb` | {'int': 8929} |
| `chromeRenderers` | {'int': 8929} |
| `chromeTabs` | {'int': 8929} |
| `chromeTabsProbedProfiles` | {'int': 8929} |
| `chromeUtilityPssKb` | {'int': 8929} |
| `desktopPssKb` | {'int': 8929} |
| `hostPssKb` | {'int': 8929} |
| `kind` | {'str': 8929} |
| `memAvailableKb` | {'int': 8929} |
| `memTotalKb` | {'int': 8929} |
| `otherPssKb` | {'int': 8929} |
| `processes` | {'int': 8929} |
| `pssFallbackProcesses` | {'int': 8929} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 40} |
| `kind` | {'str': 40} |
| `source` | {'str': 40} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
