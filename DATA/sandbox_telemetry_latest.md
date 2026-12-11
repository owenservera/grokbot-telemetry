# sandbox_telemetry_parse — 2026-12-11 09:52:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4120141 lines=9187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9090 |
| `store_fuse_start` | 79 |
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
| `chromeBrowserPssKb` | {'int': 9090} |
| `chromeGpuPssKb` | {'int': 9090} |
| `chromeOtherPssKb` | {'int': 9090} |
| `chromeProcesses` | {'int': 9090} |
| `chromeProfiles` | {'int': 9090} |
| `chromeRendererMaxPssKb` | {'int': 9090} |
| `chromeRendererPssKb` | {'int': 9090} |
| `chromeRenderers` | {'int': 9090} |
| `chromeTabs` | {'int': 9090} |
| `chromeTabsProbedProfiles` | {'int': 9090} |
| `chromeUtilityPssKb` | {'int': 9090} |
| `desktopPssKb` | {'int': 9090} |
| `hostPssKb` | {'int': 9090} |
| `kind` | {'str': 9090} |
| `memAvailableKb` | {'int': 9090} |
| `memTotalKb` | {'int': 9090} |
| `otherPssKb` | {'int': 9090} |
| `processes` | {'int': 9090} |
| `pssFallbackProcesses` | {'int': 9090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 79} |
| `kind` | {'str': 79} |
| `source` | {'str': 79} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
