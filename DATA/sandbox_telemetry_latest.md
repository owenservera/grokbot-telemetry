# sandbox_telemetry_parse — 2026-12-11 17:01:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4248956 lines=9522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9365 |
| `store_fuse_start` | 139 |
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
| `chromeBrowserPssKb` | {'int': 9365} |
| `chromeGpuPssKb` | {'int': 9365} |
| `chromeOtherPssKb` | {'int': 9365} |
| `chromeProcesses` | {'int': 9365} |
| `chromeProfiles` | {'int': 9365} |
| `chromeRendererMaxPssKb` | {'int': 9365} |
| `chromeRendererPssKb` | {'int': 9365} |
| `chromeRenderers` | {'int': 9365} |
| `chromeTabs` | {'int': 9365} |
| `chromeTabsProbedProfiles` | {'int': 9365} |
| `chromeUtilityPssKb` | {'int': 9365} |
| `desktopPssKb` | {'int': 9365} |
| `hostPssKb` | {'int': 9365} |
| `kind` | {'str': 9365} |
| `memAvailableKb` | {'int': 9365} |
| `memTotalKb` | {'int': 9365} |
| `otherPssKb` | {'int': 9365} |
| `processes` | {'int': 9365} |
| `pssFallbackProcesses` | {'int': 9365} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 139} |
| `kind` | {'str': 139} |
| `source` | {'str': 139} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
