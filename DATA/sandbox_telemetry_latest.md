# sandbox_telemetry_parse — 2026-12-12 06:35:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4473585 lines=10134
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9839 |
| `store_fuse_start` | 277 |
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
| `chromeBrowserPssKb` | {'int': 9839} |
| `chromeGpuPssKb` | {'int': 9839} |
| `chromeOtherPssKb` | {'int': 9839} |
| `chromeProcesses` | {'int': 9839} |
| `chromeProfiles` | {'int': 9839} |
| `chromeRendererMaxPssKb` | {'int': 9839} |
| `chromeRendererPssKb` | {'int': 9839} |
| `chromeRenderers` | {'int': 9839} |
| `chromeTabs` | {'int': 9839} |
| `chromeTabsProbedProfiles` | {'int': 9839} |
| `chromeUtilityPssKb` | {'int': 9839} |
| `desktopPssKb` | {'int': 9839} |
| `hostPssKb` | {'int': 9839} |
| `kind` | {'str': 9839} |
| `memAvailableKb` | {'int': 9839} |
| `memTotalKb` | {'int': 9839} |
| `otherPssKb` | {'int': 9839} |
| `processes` | {'int': 9839} |
| `pssFallbackProcesses` | {'int': 9839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 277} |
| `kind` | {'str': 277} |
| `source` | {'str': 277} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
