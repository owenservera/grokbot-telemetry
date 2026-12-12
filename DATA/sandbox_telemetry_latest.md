# sandbox_telemetry_parse — 2026-12-12 09:12:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4521489 lines=10260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9941 |
| `store_fuse_start` | 301 |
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
| `chromeBrowserPssKb` | {'int': 9941} |
| `chromeGpuPssKb` | {'int': 9941} |
| `chromeOtherPssKb` | {'int': 9941} |
| `chromeProcesses` | {'int': 9941} |
| `chromeProfiles` | {'int': 9941} |
| `chromeRendererMaxPssKb` | {'int': 9941} |
| `chromeRendererPssKb` | {'int': 9941} |
| `chromeRenderers` | {'int': 9941} |
| `chromeTabs` | {'int': 9941} |
| `chromeTabsProbedProfiles` | {'int': 9941} |
| `chromeUtilityPssKb` | {'int': 9941} |
| `desktopPssKb` | {'int': 9941} |
| `hostPssKb` | {'int': 9941} |
| `kind` | {'str': 9941} |
| `memAvailableKb` | {'int': 9941} |
| `memTotalKb` | {'int': 9941} |
| `otherPssKb` | {'int': 9941} |
| `processes` | {'int': 9941} |
| `pssFallbackProcesses` | {'int': 9941} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 301} |
| `kind` | {'str': 301} |
| `source` | {'str': 301} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
