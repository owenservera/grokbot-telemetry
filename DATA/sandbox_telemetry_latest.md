# sandbox_telemetry_parse — 2026-12-11 13:07:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4178152 lines=9337
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9214 |
| `store_fuse_start` | 105 |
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
| `chromeBrowserPssKb` | {'int': 9214} |
| `chromeGpuPssKb` | {'int': 9214} |
| `chromeOtherPssKb` | {'int': 9214} |
| `chromeProcesses` | {'int': 9214} |
| `chromeProfiles` | {'int': 9214} |
| `chromeRendererMaxPssKb` | {'int': 9214} |
| `chromeRendererPssKb` | {'int': 9214} |
| `chromeRenderers` | {'int': 9214} |
| `chromeTabs` | {'int': 9214} |
| `chromeTabsProbedProfiles` | {'int': 9214} |
| `chromeUtilityPssKb` | {'int': 9214} |
| `desktopPssKb` | {'int': 9214} |
| `hostPssKb` | {'int': 9214} |
| `kind` | {'str': 9214} |
| `memAvailableKb` | {'int': 9214} |
| `memTotalKb` | {'int': 9214} |
| `otherPssKb` | {'int': 9214} |
| `processes` | {'int': 9214} |
| `pssFallbackProcesses` | {'int': 9214} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 105} |
| `kind` | {'str': 105} |
| `source` | {'str': 105} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
