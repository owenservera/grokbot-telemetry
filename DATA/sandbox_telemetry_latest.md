# sandbox_telemetry_parse — 2026-12-11 04:42:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4027410 lines=8941
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8893 |
| `store_fuse_start` | 30 |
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
| `chromeBrowserPssKb` | {'int': 8893} |
| `chromeGpuPssKb` | {'int': 8893} |
| `chromeOtherPssKb` | {'int': 8893} |
| `chromeProcesses` | {'int': 8893} |
| `chromeProfiles` | {'int': 8893} |
| `chromeRendererMaxPssKb` | {'int': 8893} |
| `chromeRendererPssKb` | {'int': 8893} |
| `chromeRenderers` | {'int': 8893} |
| `chromeTabs` | {'int': 8893} |
| `chromeTabsProbedProfiles` | {'int': 8893} |
| `chromeUtilityPssKb` | {'int': 8893} |
| `desktopPssKb` | {'int': 8893} |
| `hostPssKb` | {'int': 8893} |
| `kind` | {'str': 8893} |
| `memAvailableKb` | {'int': 8893} |
| `memTotalKb` | {'int': 8893} |
| `otherPssKb` | {'int': 8893} |
| `processes` | {'int': 8893} |
| `pssFallbackProcesses` | {'int': 8893} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 30} |
| `kind` | {'str': 30} |
| `source` | {'str': 30} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
