# sandbox_telemetry_parse — 2026-12-11 03:03:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3998982 lines=8864
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8833 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 13 |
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
| `chromeBrowserPssKb` | {'int': 8833} |
| `chromeGpuPssKb` | {'int': 8833} |
| `chromeOtherPssKb` | {'int': 8833} |
| `chromeProcesses` | {'int': 8833} |
| `chromeProfiles` | {'int': 8833} |
| `chromeRendererMaxPssKb` | {'int': 8833} |
| `chromeRendererPssKb` | {'int': 8833} |
| `chromeRenderers` | {'int': 8833} |
| `chromeTabs` | {'int': 8833} |
| `chromeTabsProbedProfiles` | {'int': 8833} |
| `chromeUtilityPssKb` | {'int': 8833} |
| `desktopPssKb` | {'int': 8833} |
| `hostPssKb` | {'int': 8833} |
| `kind` | {'str': 8833} |
| `memAvailableKb` | {'int': 8833} |
| `memTotalKb` | {'int': 8833} |
| `otherPssKb` | {'int': 8833} |
| `processes` | {'int': 8833} |
| `pssFallbackProcesses` | {'int': 8833} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 13} |
| `kind` | {'str': 13} |
| `source` | {'str': 13} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
