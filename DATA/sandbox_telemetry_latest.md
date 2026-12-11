# sandbox_telemetry_parse — 2026-12-11 06:54:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4069215 lines=9051
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8982 |
| `store_fuse_start` | 51 |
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
| `chromeBrowserPssKb` | {'int': 8982} |
| `chromeGpuPssKb` | {'int': 8982} |
| `chromeOtherPssKb` | {'int': 8982} |
| `chromeProcesses` | {'int': 8982} |
| `chromeProfiles` | {'int': 8982} |
| `chromeRendererMaxPssKb` | {'int': 8982} |
| `chromeRendererPssKb` | {'int': 8982} |
| `chromeRenderers` | {'int': 8982} |
| `chromeTabs` | {'int': 8982} |
| `chromeTabsProbedProfiles` | {'int': 8982} |
| `chromeUtilityPssKb` | {'int': 8982} |
| `desktopPssKb` | {'int': 8982} |
| `hostPssKb` | {'int': 8982} |
| `kind` | {'str': 8982} |
| `memAvailableKb` | {'int': 8982} |
| `memTotalKb` | {'int': 8982} |
| `otherPssKb` | {'int': 8982} |
| `processes` | {'int': 8982} |
| `pssFallbackProcesses` | {'int': 8982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 51} |
| `kind` | {'str': 51} |
| `source` | {'str': 51} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
