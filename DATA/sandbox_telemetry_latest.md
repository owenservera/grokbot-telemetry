# sandbox_telemetry_parse — 2026-12-11 03:36:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4008496 lines=8890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8853 |
| `store_fuse_start` | 19 |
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
| `chromeBrowserPssKb` | {'int': 8853} |
| `chromeGpuPssKb` | {'int': 8853} |
| `chromeOtherPssKb` | {'int': 8853} |
| `chromeProcesses` | {'int': 8853} |
| `chromeProfiles` | {'int': 8853} |
| `chromeRendererMaxPssKb` | {'int': 8853} |
| `chromeRendererPssKb` | {'int': 8853} |
| `chromeRenderers` | {'int': 8853} |
| `chromeTabs` | {'int': 8853} |
| `chromeTabsProbedProfiles` | {'int': 8853} |
| `chromeUtilityPssKb` | {'int': 8853} |
| `desktopPssKb` | {'int': 8853} |
| `hostPssKb` | {'int': 8853} |
| `kind` | {'str': 8853} |
| `memAvailableKb` | {'int': 8853} |
| `memTotalKb` | {'int': 8853} |
| `otherPssKb` | {'int': 8853} |
| `processes` | {'int': 8853} |
| `pssFallbackProcesses` | {'int': 8853} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 19} |
| `kind` | {'str': 19} |
| `source` | {'str': 19} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
