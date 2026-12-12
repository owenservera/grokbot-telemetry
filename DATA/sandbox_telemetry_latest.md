# sandbox_telemetry_parse — 2026-12-12 11:17:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4556818 lines=10359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10015 |
| `store_fuse_start` | 326 |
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
| `chromeBrowserPssKb` | {'int': 10015} |
| `chromeGpuPssKb` | {'int': 10015} |
| `chromeOtherPssKb` | {'int': 10015} |
| `chromeProcesses` | {'int': 10015} |
| `chromeProfiles` | {'int': 10015} |
| `chromeRendererMaxPssKb` | {'int': 10015} |
| `chromeRendererPssKb` | {'int': 10015} |
| `chromeRenderers` | {'int': 10015} |
| `chromeTabs` | {'int': 10015} |
| `chromeTabsProbedProfiles` | {'int': 10015} |
| `chromeUtilityPssKb` | {'int': 10015} |
| `desktopPssKb` | {'int': 10015} |
| `hostPssKb` | {'int': 10015} |
| `kind` | {'str': 10015} |
| `memAvailableKb` | {'int': 10015} |
| `memTotalKb` | {'int': 10015} |
| `otherPssKb` | {'int': 10015} |
| `processes` | {'int': 10015} |
| `pssFallbackProcesses` | {'int': 10015} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 326} |
| `kind` | {'str': 326} |
| `source` | {'str': 326} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
