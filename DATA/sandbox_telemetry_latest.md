# sandbox_telemetry_parse — 2026-12-12 07:47:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4495197 lines=10191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9885 |
| `store_fuse_start` | 288 |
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
| `chromeBrowserPssKb` | {'int': 9885} |
| `chromeGpuPssKb` | {'int': 9885} |
| `chromeOtherPssKb` | {'int': 9885} |
| `chromeProcesses` | {'int': 9885} |
| `chromeProfiles` | {'int': 9885} |
| `chromeRendererMaxPssKb` | {'int': 9885} |
| `chromeRendererPssKb` | {'int': 9885} |
| `chromeRenderers` | {'int': 9885} |
| `chromeTabs` | {'int': 9885} |
| `chromeTabsProbedProfiles` | {'int': 9885} |
| `chromeUtilityPssKb` | {'int': 9885} |
| `desktopPssKb` | {'int': 9885} |
| `hostPssKb` | {'int': 9885} |
| `kind` | {'str': 9885} |
| `memAvailableKb` | {'int': 9885} |
| `memTotalKb` | {'int': 9885} |
| `otherPssKb` | {'int': 9885} |
| `processes` | {'int': 9885} |
| `pssFallbackProcesses` | {'int': 9885} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 288} |
| `kind` | {'str': 288} |
| `source` | {'str': 288} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
