# sandbox_telemetry_parse — 2026-12-11 18:52:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4280684 lines=9608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9432 |
| `store_fuse_start` | 158 |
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
| `chromeBrowserPssKb` | {'int': 9432} |
| `chromeGpuPssKb` | {'int': 9432} |
| `chromeOtherPssKb` | {'int': 9432} |
| `chromeProcesses` | {'int': 9432} |
| `chromeProfiles` | {'int': 9432} |
| `chromeRendererMaxPssKb` | {'int': 9432} |
| `chromeRendererPssKb` | {'int': 9432} |
| `chromeRenderers` | {'int': 9432} |
| `chromeTabs` | {'int': 9432} |
| `chromeTabsProbedProfiles` | {'int': 9432} |
| `chromeUtilityPssKb` | {'int': 9432} |
| `desktopPssKb` | {'int': 9432} |
| `hostPssKb` | {'int': 9432} |
| `kind` | {'str': 9432} |
| `memAvailableKb` | {'int': 9432} |
| `memTotalKb` | {'int': 9432} |
| `otherPssKb` | {'int': 9432} |
| `processes` | {'int': 9432} |
| `pssFallbackProcesses` | {'int': 9432} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 158} |
| `kind` | {'str': 158} |
| `source` | {'str': 158} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
