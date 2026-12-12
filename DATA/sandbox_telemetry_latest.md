# sandbox_telemetry_parse — 2026-12-12 13:27:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4595996 lines=10464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10098 |
| `store_fuse_start` | 348 |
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
| `chromeBrowserPssKb` | {'int': 10098} |
| `chromeGpuPssKb` | {'int': 10098} |
| `chromeOtherPssKb` | {'int': 10098} |
| `chromeProcesses` | {'int': 10098} |
| `chromeProfiles` | {'int': 10098} |
| `chromeRendererMaxPssKb` | {'int': 10098} |
| `chromeRendererPssKb` | {'int': 10098} |
| `chromeRenderers` | {'int': 10098} |
| `chromeTabs` | {'int': 10098} |
| `chromeTabsProbedProfiles` | {'int': 10098} |
| `chromeUtilityPssKb` | {'int': 10098} |
| `desktopPssKb` | {'int': 10098} |
| `hostPssKb` | {'int': 10098} |
| `kind` | {'str': 10098} |
| `memAvailableKb` | {'int': 10098} |
| `memTotalKb` | {'int': 10098} |
| `otherPssKb` | {'int': 10098} |
| `processes` | {'int': 10098} |
| `pssFallbackProcesses` | {'int': 10098} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 348} |
| `kind` | {'str': 348} |
| `source` | {'str': 348} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
