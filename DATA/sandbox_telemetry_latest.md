# sandbox_telemetry_parse — 2026-12-12 06:26:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4471250 lines=10128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9834 |
| `store_fuse_start` | 276 |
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
| `chromeBrowserPssKb` | {'int': 9834} |
| `chromeGpuPssKb` | {'int': 9834} |
| `chromeOtherPssKb` | {'int': 9834} |
| `chromeProcesses` | {'int': 9834} |
| `chromeProfiles` | {'int': 9834} |
| `chromeRendererMaxPssKb` | {'int': 9834} |
| `chromeRendererPssKb` | {'int': 9834} |
| `chromeRenderers` | {'int': 9834} |
| `chromeTabs` | {'int': 9834} |
| `chromeTabsProbedProfiles` | {'int': 9834} |
| `chromeUtilityPssKb` | {'int': 9834} |
| `desktopPssKb` | {'int': 9834} |
| `hostPssKb` | {'int': 9834} |
| `kind` | {'str': 9834} |
| `memAvailableKb` | {'int': 9834} |
| `memTotalKb` | {'int': 9834} |
| `otherPssKb` | {'int': 9834} |
| `processes` | {'int': 9834} |
| `pssFallbackProcesses` | {'int': 9834} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
