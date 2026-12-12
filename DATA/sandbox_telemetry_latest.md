# sandbox_telemetry_parse — 2026-12-12 08:48:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4512225 lines=10237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9921 |
| `store_fuse_start` | 298 |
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
| `chromeBrowserPssKb` | {'int': 9921} |
| `chromeGpuPssKb` | {'int': 9921} |
| `chromeOtherPssKb` | {'int': 9921} |
| `chromeProcesses` | {'int': 9921} |
| `chromeProfiles` | {'int': 9921} |
| `chromeRendererMaxPssKb` | {'int': 9921} |
| `chromeRendererPssKb` | {'int': 9921} |
| `chromeRenderers` | {'int': 9921} |
| `chromeTabs` | {'int': 9921} |
| `chromeTabsProbedProfiles` | {'int': 9921} |
| `chromeUtilityPssKb` | {'int': 9921} |
| `desktopPssKb` | {'int': 9921} |
| `hostPssKb` | {'int': 9921} |
| `kind` | {'str': 9921} |
| `memAvailableKb` | {'int': 9921} |
| `memTotalKb` | {'int': 9921} |
| `otherPssKb` | {'int': 9921} |
| `processes` | {'int': 9921} |
| `pssFallbackProcesses` | {'int': 9921} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 298} |
| `kind` | {'str': 298} |
| `source` | {'str': 298} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
