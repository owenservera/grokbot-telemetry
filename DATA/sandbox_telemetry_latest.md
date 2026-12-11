# sandbox_telemetry_parse — 2026-12-11 02:07:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3981540 lines=8818
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8796 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `store_fuse_start` | 4 |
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
| `chromeBrowserPssKb` | {'int': 8796} |
| `chromeGpuPssKb` | {'int': 8796} |
| `chromeOtherPssKb` | {'int': 8796} |
| `chromeProcesses` | {'int': 8796} |
| `chromeProfiles` | {'int': 8796} |
| `chromeRendererMaxPssKb` | {'int': 8796} |
| `chromeRendererPssKb` | {'int': 8796} |
| `chromeRenderers` | {'int': 8796} |
| `chromeTabs` | {'int': 8796} |
| `chromeTabsProbedProfiles` | {'int': 8796} |
| `chromeUtilityPssKb` | {'int': 8796} |
| `desktopPssKb` | {'int': 8796} |
| `hostPssKb` | {'int': 8796} |
| `kind` | {'str': 8796} |
| `memAvailableKb` | {'int': 8796} |
| `memTotalKb` | {'int': 8796} |
| `otherPssKb` | {'int': 8796} |
| `processes` | {'int': 8796} |
| `pssFallbackProcesses` | {'int': 8796} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 4} |
| `kind` | {'str': 4} |
| `source` | {'str': 4} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
