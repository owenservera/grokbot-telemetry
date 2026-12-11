# sandbox_telemetry_parse — 2026-12-11 05:49:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4046846 lines=8994
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8934 |
| `store_fuse_start` | 42 |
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
| `chromeBrowserPssKb` | {'int': 8934} |
| `chromeGpuPssKb` | {'int': 8934} |
| `chromeOtherPssKb` | {'int': 8934} |
| `chromeProcesses` | {'int': 8934} |
| `chromeProfiles` | {'int': 8934} |
| `chromeRendererMaxPssKb` | {'int': 8934} |
| `chromeRendererPssKb` | {'int': 8934} |
| `chromeRenderers` | {'int': 8934} |
| `chromeTabs` | {'int': 8934} |
| `chromeTabsProbedProfiles` | {'int': 8934} |
| `chromeUtilityPssKb` | {'int': 8934} |
| `desktopPssKb` | {'int': 8934} |
| `hostPssKb` | {'int': 8934} |
| `kind` | {'str': 8934} |
| `memAvailableKb` | {'int': 8934} |
| `memTotalKb` | {'int': 8934} |
| `otherPssKb` | {'int': 8934} |
| `processes` | {'int': 8934} |
| `pssFallbackProcesses` | {'int': 8934} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 42} |
| `kind` | {'str': 42} |
| `source` | {'str': 42} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
