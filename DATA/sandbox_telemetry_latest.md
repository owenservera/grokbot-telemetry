# sandbox_telemetry_parse — 2026-12-12 12:36:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4583487 lines=10428
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10072 |
| `store_fuse_start` | 338 |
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
| `chromeBrowserPssKb` | {'int': 10072} |
| `chromeGpuPssKb` | {'int': 10072} |
| `chromeOtherPssKb` | {'int': 10072} |
| `chromeProcesses` | {'int': 10072} |
| `chromeProfiles` | {'int': 10072} |
| `chromeRendererMaxPssKb` | {'int': 10072} |
| `chromeRendererPssKb` | {'int': 10072} |
| `chromeRenderers` | {'int': 10072} |
| `chromeTabs` | {'int': 10072} |
| `chromeTabsProbedProfiles` | {'int': 10072} |
| `chromeUtilityPssKb` | {'int': 10072} |
| `desktopPssKb` | {'int': 10072} |
| `hostPssKb` | {'int': 10072} |
| `kind` | {'str': 10072} |
| `memAvailableKb` | {'int': 10072} |
| `memTotalKb` | {'int': 10072} |
| `otherPssKb` | {'int': 10072} |
| `processes` | {'int': 10072} |
| `pssFallbackProcesses` | {'int': 10072} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 338} |
| `kind` | {'str': 338} |
| `source` | {'str': 338} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
