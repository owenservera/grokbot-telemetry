# sandbox_telemetry_parse — 2026-12-11 03:49:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4010912 lines=8897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8858 |
| `store_fuse_start` | 21 |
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
| `chromeBrowserPssKb` | {'int': 8858} |
| `chromeGpuPssKb` | {'int': 8858} |
| `chromeOtherPssKb` | {'int': 8858} |
| `chromeProcesses` | {'int': 8858} |
| `chromeProfiles` | {'int': 8858} |
| `chromeRendererMaxPssKb` | {'int': 8858} |
| `chromeRendererPssKb` | {'int': 8858} |
| `chromeRenderers` | {'int': 8858} |
| `chromeTabs` | {'int': 8858} |
| `chromeTabsProbedProfiles` | {'int': 8858} |
| `chromeUtilityPssKb` | {'int': 8858} |
| `desktopPssKb` | {'int': 8858} |
| `hostPssKb` | {'int': 8858} |
| `kind` | {'str': 8858} |
| `memAvailableKb` | {'int': 8858} |
| `memTotalKb` | {'int': 8858} |
| `otherPssKb` | {'int': 8858} |
| `processes` | {'int': 8858} |
| `pssFallbackProcesses` | {'int': 8858} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 21} |
| `kind` | {'str': 21} |
| `source` | {'str': 21} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
