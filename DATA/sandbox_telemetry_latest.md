# sandbox_telemetry_parse — 2026-12-11 03:10:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4001775 lines=8871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8839 |
| `store_fuse_start` | 14 |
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
| `chromeBrowserPssKb` | {'int': 8839} |
| `chromeGpuPssKb` | {'int': 8839} |
| `chromeOtherPssKb` | {'int': 8839} |
| `chromeProcesses` | {'int': 8839} |
| `chromeProfiles` | {'int': 8839} |
| `chromeRendererMaxPssKb` | {'int': 8839} |
| `chromeRendererPssKb` | {'int': 8839} |
| `chromeRenderers` | {'int': 8839} |
| `chromeTabs` | {'int': 8839} |
| `chromeTabsProbedProfiles` | {'int': 8839} |
| `chromeUtilityPssKb` | {'int': 8839} |
| `desktopPssKb` | {'int': 8839} |
| `hostPssKb` | {'int': 8839} |
| `kind` | {'str': 8839} |
| `memAvailableKb` | {'int': 8839} |
| `memTotalKb` | {'int': 8839} |
| `otherPssKb` | {'int': 8839} |
| `processes` | {'int': 8839} |
| `pssFallbackProcesses` | {'int': 8839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 14} |
| `kind` | {'str': 14} |
| `source` | {'str': 14} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
