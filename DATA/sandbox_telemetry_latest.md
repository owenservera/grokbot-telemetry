# sandbox_telemetry_parse — 2026-12-11 23:37:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4364360 lines=9829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9610 |
| `store_fuse_start` | 201 |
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
| `chromeBrowserPssKb` | {'int': 9610} |
| `chromeGpuPssKb` | {'int': 9610} |
| `chromeOtherPssKb` | {'int': 9610} |
| `chromeProcesses` | {'int': 9610} |
| `chromeProfiles` | {'int': 9610} |
| `chromeRendererMaxPssKb` | {'int': 9610} |
| `chromeRendererPssKb` | {'int': 9610} |
| `chromeRenderers` | {'int': 9610} |
| `chromeTabs` | {'int': 9610} |
| `chromeTabsProbedProfiles` | {'int': 9610} |
| `chromeUtilityPssKb` | {'int': 9610} |
| `desktopPssKb` | {'int': 9610} |
| `hostPssKb` | {'int': 9610} |
| `kind` | {'str': 9610} |
| `memAvailableKb` | {'int': 9610} |
| `memTotalKb` | {'int': 9610} |
| `otherPssKb` | {'int': 9610} |
| `processes` | {'int': 9610} |
| `pssFallbackProcesses` | {'int': 9610} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 201} |
| `kind` | {'str': 201} |
| `source` | {'str': 201} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
