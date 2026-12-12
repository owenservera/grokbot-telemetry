# sandbox_telemetry_parse — 2026-12-12 12:46:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4585899 lines=10435
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10077 |
| `store_fuse_start` | 340 |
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
| `chromeBrowserPssKb` | {'int': 10077} |
| `chromeGpuPssKb` | {'int': 10077} |
| `chromeOtherPssKb` | {'int': 10077} |
| `chromeProcesses` | {'int': 10077} |
| `chromeProfiles` | {'int': 10077} |
| `chromeRendererMaxPssKb` | {'int': 10077} |
| `chromeRendererPssKb` | {'int': 10077} |
| `chromeRenderers` | {'int': 10077} |
| `chromeTabs` | {'int': 10077} |
| `chromeTabsProbedProfiles` | {'int': 10077} |
| `chromeUtilityPssKb` | {'int': 10077} |
| `desktopPssKb` | {'int': 10077} |
| `hostPssKb` | {'int': 10077} |
| `kind` | {'str': 10077} |
| `memAvailableKb` | {'int': 10077} |
| `memTotalKb` | {'int': 10077} |
| `otherPssKb` | {'int': 10077} |
| `processes` | {'int': 10077} |
| `pssFallbackProcesses` | {'int': 10077} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 340} |
| `kind` | {'str': 340} |
| `source` | {'str': 340} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
