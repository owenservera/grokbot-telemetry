# sandbox_telemetry_parse — 2026-12-12 03:00:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4416783 lines=9975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9720 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 9720} |
| `chromeGpuPssKb` | {'int': 9720} |
| `chromeOtherPssKb` | {'int': 9720} |
| `chromeProcesses` | {'int': 9720} |
| `chromeProfiles` | {'int': 9720} |
| `chromeRendererMaxPssKb` | {'int': 9720} |
| `chromeRendererPssKb` | {'int': 9720} |
| `chromeRenderers` | {'int': 9720} |
| `chromeTabs` | {'int': 9720} |
| `chromeTabsProbedProfiles` | {'int': 9720} |
| `chromeUtilityPssKb` | {'int': 9720} |
| `desktopPssKb` | {'int': 9720} |
| `hostPssKb` | {'int': 9720} |
| `kind` | {'str': 9720} |
| `memAvailableKb` | {'int': 9720} |
| `memTotalKb` | {'int': 9720} |
| `otherPssKb` | {'int': 9720} |
| `processes` | {'int': 9720} |
| `pssFallbackProcesses` | {'int': 9720} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
