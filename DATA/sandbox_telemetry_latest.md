# sandbox_telemetry_parse — 2026-12-12 12:10:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4574143 lines=10404
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10052 |
| `store_fuse_start` | 334 |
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
| `chromeBrowserPssKb` | {'int': 10052} |
| `chromeGpuPssKb` | {'int': 10052} |
| `chromeOtherPssKb` | {'int': 10052} |
| `chromeProcesses` | {'int': 10052} |
| `chromeProfiles` | {'int': 10052} |
| `chromeRendererMaxPssKb` | {'int': 10052} |
| `chromeRendererPssKb` | {'int': 10052} |
| `chromeRenderers` | {'int': 10052} |
| `chromeTabs` | {'int': 10052} |
| `chromeTabsProbedProfiles` | {'int': 10052} |
| `chromeUtilityPssKb` | {'int': 10052} |
| `desktopPssKb` | {'int': 10052} |
| `hostPssKb` | {'int': 10052} |
| `kind` | {'str': 10052} |
| `memAvailableKb` | {'int': 10052} |
| `memTotalKb` | {'int': 10052} |
| `otherPssKb` | {'int': 10052} |
| `processes` | {'int': 10052} |
| `pssFallbackProcesses` | {'int': 10052} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 334} |
| `kind` | {'str': 334} |
| `source` | {'str': 334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
