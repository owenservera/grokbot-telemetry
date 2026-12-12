# sandbox_telemetry_parse — 2026-12-12 08:43:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4509965 lines=10232
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9916 |
| `store_fuse_start` | 298 |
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
| `chromeBrowserPssKb` | {'int': 9916} |
| `chromeGpuPssKb` | {'int': 9916} |
| `chromeOtherPssKb` | {'int': 9916} |
| `chromeProcesses` | {'int': 9916} |
| `chromeProfiles` | {'int': 9916} |
| `chromeRendererMaxPssKb` | {'int': 9916} |
| `chromeRendererPssKb` | {'int': 9916} |
| `chromeRenderers` | {'int': 9916} |
| `chromeTabs` | {'int': 9916} |
| `chromeTabsProbedProfiles` | {'int': 9916} |
| `chromeUtilityPssKb` | {'int': 9916} |
| `desktopPssKb` | {'int': 9916} |
| `hostPssKb` | {'int': 9916} |
| `kind` | {'str': 9916} |
| `memAvailableKb` | {'int': 9916} |
| `memTotalKb` | {'int': 9916} |
| `otherPssKb` | {'int': 9916} |
| `processes` | {'int': 9916} |
| `pssFallbackProcesses` | {'int': 9916} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 298} |
| `kind` | {'str': 298} |
| `source` | {'str': 298} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
