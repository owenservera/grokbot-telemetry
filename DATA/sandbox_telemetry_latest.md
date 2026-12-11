# sandbox_telemetry_parse — 2026-12-11 07:36:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4083602 lines=9087
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9013 |
| `store_fuse_start` | 56 |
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
| `chromeBrowserPssKb` | {'int': 9013} |
| `chromeGpuPssKb` | {'int': 9013} |
| `chromeOtherPssKb` | {'int': 9013} |
| `chromeProcesses` | {'int': 9013} |
| `chromeProfiles` | {'int': 9013} |
| `chromeRendererMaxPssKb` | {'int': 9013} |
| `chromeRendererPssKb` | {'int': 9013} |
| `chromeRenderers` | {'int': 9013} |
| `chromeTabs` | {'int': 9013} |
| `chromeTabsProbedProfiles` | {'int': 9013} |
| `chromeUtilityPssKb` | {'int': 9013} |
| `desktopPssKb` | {'int': 9013} |
| `hostPssKb` | {'int': 9013} |
| `kind` | {'str': 9013} |
| `memAvailableKb` | {'int': 9013} |
| `memTotalKb` | {'int': 9013} |
| `otherPssKb` | {'int': 9013} |
| `processes` | {'int': 9013} |
| `pssFallbackProcesses` | {'int': 9013} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 56} |
| `kind` | {'str': 56} |
| `source` | {'str': 56} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
