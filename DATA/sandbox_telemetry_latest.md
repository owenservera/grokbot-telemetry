# sandbox_telemetry_parse — 2026-12-11 15:29:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4220781 lines=9448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9305 |
| `store_fuse_start` | 125 |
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
| `chromeBrowserPssKb` | {'int': 9305} |
| `chromeGpuPssKb` | {'int': 9305} |
| `chromeOtherPssKb` | {'int': 9305} |
| `chromeProcesses` | {'int': 9305} |
| `chromeProfiles` | {'int': 9305} |
| `chromeRendererMaxPssKb` | {'int': 9305} |
| `chromeRendererPssKb` | {'int': 9305} |
| `chromeRenderers` | {'int': 9305} |
| `chromeTabs` | {'int': 9305} |
| `chromeTabsProbedProfiles` | {'int': 9305} |
| `chromeUtilityPssKb` | {'int': 9305} |
| `desktopPssKb` | {'int': 9305} |
| `hostPssKb` | {'int': 9305} |
| `kind` | {'str': 9305} |
| `memAvailableKb` | {'int': 9305} |
| `memTotalKb` | {'int': 9305} |
| `otherPssKb` | {'int': 9305} |
| `processes` | {'int': 9305} |
| `pssFallbackProcesses` | {'int': 9305} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 125} |
| `kind` | {'str': 125} |
| `source` | {'str': 125} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
