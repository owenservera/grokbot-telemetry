# sandbox_telemetry_parse — 2026-12-12 14:23:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4611058 lines=10504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10130 |
| `store_fuse_start` | 356 |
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
| `chromeBrowserPssKb` | {'int': 10130} |
| `chromeGpuPssKb` | {'int': 10130} |
| `chromeOtherPssKb` | {'int': 10130} |
| `chromeProcesses` | {'int': 10130} |
| `chromeProfiles` | {'int': 10130} |
| `chromeRendererMaxPssKb` | {'int': 10130} |
| `chromeRendererPssKb` | {'int': 10130} |
| `chromeRenderers` | {'int': 10130} |
| `chromeTabs` | {'int': 10130} |
| `chromeTabsProbedProfiles` | {'int': 10130} |
| `chromeUtilityPssKb` | {'int': 10130} |
| `desktopPssKb` | {'int': 10130} |
| `hostPssKb` | {'int': 10130} |
| `kind` | {'str': 10130} |
| `memAvailableKb` | {'int': 10130} |
| `memTotalKb` | {'int': 10130} |
| `otherPssKb` | {'int': 10130} |
| `processes` | {'int': 10130} |
| `pssFallbackProcesses` | {'int': 10130} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 356} |
| `kind` | {'str': 356} |
| `source` | {'str': 356} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
