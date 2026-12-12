# sandbox_telemetry_parse — 2026-12-12 04:24:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4436971 lines=10033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9762 |
| `store_fuse_start` | 253 |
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
| `chromeBrowserPssKb` | {'int': 9762} |
| `chromeGpuPssKb` | {'int': 9762} |
| `chromeOtherPssKb` | {'int': 9762} |
| `chromeProcesses` | {'int': 9762} |
| `chromeProfiles` | {'int': 9762} |
| `chromeRendererMaxPssKb` | {'int': 9762} |
| `chromeRendererPssKb` | {'int': 9762} |
| `chromeRenderers` | {'int': 9762} |
| `chromeTabs` | {'int': 9762} |
| `chromeTabsProbedProfiles` | {'int': 9762} |
| `chromeUtilityPssKb` | {'int': 9762} |
| `desktopPssKb` | {'int': 9762} |
| `hostPssKb` | {'int': 9762} |
| `kind` | {'str': 9762} |
| `memAvailableKb` | {'int': 9762} |
| `memTotalKb` | {'int': 9762} |
| `otherPssKb` | {'int': 9762} |
| `processes` | {'int': 9762} |
| `pssFallbackProcesses` | {'int': 9762} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 253} |
| `kind` | {'str': 253} |
| `source` | {'str': 253} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
