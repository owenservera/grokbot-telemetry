# sandbox_telemetry_parse — 2026-12-12 13:49:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4601714 lines=10480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10110 |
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
| `chromeBrowserPssKb` | {'int': 10110} |
| `chromeGpuPssKb` | {'int': 10110} |
| `chromeOtherPssKb` | {'int': 10110} |
| `chromeProcesses` | {'int': 10110} |
| `chromeProfiles` | {'int': 10110} |
| `chromeRendererMaxPssKb` | {'int': 10110} |
| `chromeRendererPssKb` | {'int': 10110} |
| `chromeRenderers` | {'int': 10110} |
| `chromeTabs` | {'int': 10110} |
| `chromeTabsProbedProfiles` | {'int': 10110} |
| `chromeUtilityPssKb` | {'int': 10110} |
| `desktopPssKb` | {'int': 10110} |
| `hostPssKb` | {'int': 10110} |
| `kind` | {'str': 10110} |
| `memAvailableKb` | {'int': 10110} |
| `memTotalKb` | {'int': 10110} |
| `otherPssKb` | {'int': 10110} |
| `processes` | {'int': 10110} |
| `pssFallbackProcesses` | {'int': 10110} |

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
