# sandbox_telemetry_parse — 2026-12-12 06:21:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4468990 lines=10123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9829 |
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
| `chromeBrowserPssKb` | {'int': 9829} |
| `chromeGpuPssKb` | {'int': 9829} |
| `chromeOtherPssKb` | {'int': 9829} |
| `chromeProcesses` | {'int': 9829} |
| `chromeProfiles` | {'int': 9829} |
| `chromeRendererMaxPssKb` | {'int': 9829} |
| `chromeRendererPssKb` | {'int': 9829} |
| `chromeRenderers` | {'int': 9829} |
| `chromeTabs` | {'int': 9829} |
| `chromeTabsProbedProfiles` | {'int': 9829} |
| `chromeUtilityPssKb` | {'int': 9829} |
| `desktopPssKb` | {'int': 9829} |
| `hostPssKb` | {'int': 9829} |
| `kind` | {'str': 9829} |
| `memAvailableKb` | {'int': 9829} |
| `memTotalKb` | {'int': 9829} |
| `otherPssKb` | {'int': 9829} |
| `processes` | {'int': 9829} |
| `pssFallbackProcesses` | {'int': 9829} |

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
