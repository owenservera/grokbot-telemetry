# sandbox_telemetry_parse — 2026-12-11 10:44:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4134682 lines=9225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9121 |
| `store_fuse_start` | 86 |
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
| `chromeBrowserPssKb` | {'int': 9121} |
| `chromeGpuPssKb` | {'int': 9121} |
| `chromeOtherPssKb` | {'int': 9121} |
| `chromeProcesses` | {'int': 9121} |
| `chromeProfiles` | {'int': 9121} |
| `chromeRendererMaxPssKb` | {'int': 9121} |
| `chromeRendererPssKb` | {'int': 9121} |
| `chromeRenderers` | {'int': 9121} |
| `chromeTabs` | {'int': 9121} |
| `chromeTabsProbedProfiles` | {'int': 9121} |
| `chromeUtilityPssKb` | {'int': 9121} |
| `desktopPssKb` | {'int': 9121} |
| `hostPssKb` | {'int': 9121} |
| `kind` | {'str': 9121} |
| `memAvailableKb` | {'int': 9121} |
| `memTotalKb` | {'int': 9121} |
| `otherPssKb` | {'int': 9121} |
| `processes` | {'int': 9121} |
| `pssFallbackProcesses` | {'int': 9121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 86} |
| `kind` | {'str': 86} |
| `source` | {'str': 86} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
