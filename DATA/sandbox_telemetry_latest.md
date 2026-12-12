# sandbox_telemetry_parse — 2026-12-12 13:54:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4603974 lines=10485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10115 |
| `store_fuse_start` | 352 |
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
| `chromeBrowserPssKb` | {'int': 10115} |
| `chromeGpuPssKb` | {'int': 10115} |
| `chromeOtherPssKb` | {'int': 10115} |
| `chromeProcesses` | {'int': 10115} |
| `chromeProfiles` | {'int': 10115} |
| `chromeRendererMaxPssKb` | {'int': 10115} |
| `chromeRendererPssKb` | {'int': 10115} |
| `chromeRenderers` | {'int': 10115} |
| `chromeTabs` | {'int': 10115} |
| `chromeTabsProbedProfiles` | {'int': 10115} |
| `chromeUtilityPssKb` | {'int': 10115} |
| `desktopPssKb` | {'int': 10115} |
| `hostPssKb` | {'int': 10115} |
| `kind` | {'str': 10115} |
| `memAvailableKb` | {'int': 10115} |
| `memTotalKb` | {'int': 10115} |
| `otherPssKb` | {'int': 10115} |
| `processes` | {'int': 10115} |
| `pssFallbackProcesses` | {'int': 10115} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 352} |
| `kind` | {'str': 352} |
| `source` | {'str': 352} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
