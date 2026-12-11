# sandbox_telemetry_parse — 2026-12-11 07:31:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4081342 lines=9082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9008 |
| `store_fuse_start` | 56 |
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
| `chromeBrowserPssKb` | {'int': 9008} |
| `chromeGpuPssKb` | {'int': 9008} |
| `chromeOtherPssKb` | {'int': 9008} |
| `chromeProcesses` | {'int': 9008} |
| `chromeProfiles` | {'int': 9008} |
| `chromeRendererMaxPssKb` | {'int': 9008} |
| `chromeRendererPssKb` | {'int': 9008} |
| `chromeRenderers` | {'int': 9008} |
| `chromeTabs` | {'int': 9008} |
| `chromeTabsProbedProfiles` | {'int': 9008} |
| `chromeUtilityPssKb` | {'int': 9008} |
| `desktopPssKb` | {'int': 9008} |
| `hostPssKb` | {'int': 9008} |
| `kind` | {'str': 9008} |
| `memAvailableKb` | {'int': 9008} |
| `memTotalKb` | {'int': 9008} |
| `otherPssKb` | {'int': 9008} |
| `processes` | {'int': 9008} |
| `pssFallbackProcesses` | {'int': 9008} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 56} |
| `kind` | {'str': 56} |
| `source` | {'str': 56} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
