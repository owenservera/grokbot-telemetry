# sandbox_telemetry_parse — 2026-12-11 09:45:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4117805 lines=9181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9085 |
| `store_fuse_start` | 78 |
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
| `chromeBrowserPssKb` | {'int': 9085} |
| `chromeGpuPssKb` | {'int': 9085} |
| `chromeOtherPssKb` | {'int': 9085} |
| `chromeProcesses` | {'int': 9085} |
| `chromeProfiles` | {'int': 9085} |
| `chromeRendererMaxPssKb` | {'int': 9085} |
| `chromeRendererPssKb` | {'int': 9085} |
| `chromeRenderers` | {'int': 9085} |
| `chromeTabs` | {'int': 9085} |
| `chromeTabsProbedProfiles` | {'int': 9085} |
| `chromeUtilityPssKb` | {'int': 9085} |
| `desktopPssKb` | {'int': 9085} |
| `hostPssKb` | {'int': 9085} |
| `kind` | {'str': 9085} |
| `memAvailableKb` | {'int': 9085} |
| `memTotalKb` | {'int': 9085} |
| `otherPssKb` | {'int': 9085} |
| `processes` | {'int': 9085} |
| `pssFallbackProcesses` | {'int': 9085} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 78} |
| `kind` | {'str': 78} |
| `source` | {'str': 78} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
