# sandbox_telemetry_parse — 2026-12-11 11:34:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4153365 lines=9268
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9162 |
| `store_fuse_start` | 88 |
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
| `chromeBrowserPssKb` | {'int': 9162} |
| `chromeGpuPssKb` | {'int': 9162} |
| `chromeOtherPssKb` | {'int': 9162} |
| `chromeProcesses` | {'int': 9162} |
| `chromeProfiles` | {'int': 9162} |
| `chromeRendererMaxPssKb` | {'int': 9162} |
| `chromeRendererPssKb` | {'int': 9162} |
| `chromeRenderers` | {'int': 9162} |
| `chromeTabs` | {'int': 9162} |
| `chromeTabsProbedProfiles` | {'int': 9162} |
| `chromeUtilityPssKb` | {'int': 9162} |
| `desktopPssKb` | {'int': 9162} |
| `hostPssKb` | {'int': 9162} |
| `kind` | {'str': 9162} |
| `memAvailableKb` | {'int': 9162} |
| `memTotalKb` | {'int': 9162} |
| `otherPssKb` | {'int': 9162} |
| `processes` | {'int': 9162} |
| `pssFallbackProcesses` | {'int': 9162} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 88} |
| `kind` | {'str': 88} |
| `source` | {'str': 88} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
