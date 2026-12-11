# sandbox_telemetry_parse — 2026-12-11 19:38:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4296122 lines=9648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9465 |
| `store_fuse_start` | 165 |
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
| `chromeBrowserPssKb` | {'int': 9465} |
| `chromeGpuPssKb` | {'int': 9465} |
| `chromeOtherPssKb` | {'int': 9465} |
| `chromeProcesses` | {'int': 9465} |
| `chromeProfiles` | {'int': 9465} |
| `chromeRendererMaxPssKb` | {'int': 9465} |
| `chromeRendererPssKb` | {'int': 9465} |
| `chromeRenderers` | {'int': 9465} |
| `chromeTabs` | {'int': 9465} |
| `chromeTabsProbedProfiles` | {'int': 9465} |
| `chromeUtilityPssKb` | {'int': 9465} |
| `desktopPssKb` | {'int': 9465} |
| `hostPssKb` | {'int': 9465} |
| `kind` | {'str': 9465} |
| `memAvailableKb` | {'int': 9465} |
| `memTotalKb` | {'int': 9465} |
| `otherPssKb` | {'int': 9465} |
| `processes` | {'int': 9465} |
| `pssFallbackProcesses` | {'int': 9465} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 165} |
| `kind` | {'str': 165} |
| `source` | {'str': 165} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
