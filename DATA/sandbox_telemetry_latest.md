# sandbox_telemetry_parse — 2026-12-11 10:04:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4122552 lines=9194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9095 |
| `store_fuse_start` | 81 |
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
| `chromeBrowserPssKb` | {'int': 9095} |
| `chromeGpuPssKb` | {'int': 9095} |
| `chromeOtherPssKb` | {'int': 9095} |
| `chromeProcesses` | {'int': 9095} |
| `chromeProfiles` | {'int': 9095} |
| `chromeRendererMaxPssKb` | {'int': 9095} |
| `chromeRendererPssKb` | {'int': 9095} |
| `chromeRenderers` | {'int': 9095} |
| `chromeTabs` | {'int': 9095} |
| `chromeTabsProbedProfiles` | {'int': 9095} |
| `chromeUtilityPssKb` | {'int': 9095} |
| `desktopPssKb` | {'int': 9095} |
| `hostPssKb` | {'int': 9095} |
| `kind` | {'str': 9095} |
| `memAvailableKb` | {'int': 9095} |
| `memTotalKb` | {'int': 9095} |
| `otherPssKb` | {'int': 9095} |
| `processes` | {'int': 9095} |
| `pssFallbackProcesses` | {'int': 9095} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 81} |
| `kind` | {'str': 81} |
| `source` | {'str': 81} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
