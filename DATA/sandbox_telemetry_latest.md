# sandbox_telemetry_parse — 2026-12-11 21:00:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4321280 lines=9712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9519 |
| `store_fuse_start` | 175 |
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
| `chromeBrowserPssKb` | {'int': 9519} |
| `chromeGpuPssKb` | {'int': 9519} |
| `chromeOtherPssKb` | {'int': 9519} |
| `chromeProcesses` | {'int': 9519} |
| `chromeProfiles` | {'int': 9519} |
| `chromeRendererMaxPssKb` | {'int': 9519} |
| `chromeRendererPssKb` | {'int': 9519} |
| `chromeRenderers` | {'int': 9519} |
| `chromeTabs` | {'int': 9519} |
| `chromeTabsProbedProfiles` | {'int': 9519} |
| `chromeUtilityPssKb` | {'int': 9519} |
| `desktopPssKb` | {'int': 9519} |
| `hostPssKb` | {'int': 9519} |
| `kind` | {'str': 9519} |
| `memAvailableKb` | {'int': 9519} |
| `memTotalKb` | {'int': 9519} |
| `otherPssKb` | {'int': 9519} |
| `processes` | {'int': 9519} |
| `pssFallbackProcesses` | {'int': 9519} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 175} |
| `kind` | {'str': 175} |
| `source` | {'str': 175} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
