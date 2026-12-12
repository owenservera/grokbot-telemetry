# sandbox_telemetry_parse — 2026-12-12 15:13:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4628383 lines=10549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10167 |
| `store_fuse_start` | 364 |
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
| `chromeBrowserPssKb` | {'int': 10167} |
| `chromeGpuPssKb` | {'int': 10167} |
| `chromeOtherPssKb` | {'int': 10167} |
| `chromeProcesses` | {'int': 10167} |
| `chromeProfiles` | {'int': 10167} |
| `chromeRendererMaxPssKb` | {'int': 10167} |
| `chromeRendererPssKb` | {'int': 10167} |
| `chromeRenderers` | {'int': 10167} |
| `chromeTabs` | {'int': 10167} |
| `chromeTabsProbedProfiles` | {'int': 10167} |
| `chromeUtilityPssKb` | {'int': 10167} |
| `desktopPssKb` | {'int': 10167} |
| `hostPssKb` | {'int': 10167} |
| `kind` | {'str': 10167} |
| `memAvailableKb` | {'int': 10167} |
| `memTotalKb` | {'int': 10167} |
| `otherPssKb` | {'int': 10167} |
| `processes` | {'int': 10167} |
| `pssFallbackProcesses` | {'int': 10167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 364} |
| `kind` | {'str': 364} |
| `source` | {'str': 364} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
