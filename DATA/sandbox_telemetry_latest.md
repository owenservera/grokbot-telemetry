# sandbox_telemetry_parse — 2026-12-11 18:23:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4273440 lines=9587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9417 |
| `store_fuse_start` | 152 |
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
| `chromeBrowserPssKb` | {'int': 9417} |
| `chromeGpuPssKb` | {'int': 9417} |
| `chromeOtherPssKb` | {'int': 9417} |
| `chromeProcesses` | {'int': 9417} |
| `chromeProfiles` | {'int': 9417} |
| `chromeRendererMaxPssKb` | {'int': 9417} |
| `chromeRendererPssKb` | {'int': 9417} |
| `chromeRenderers` | {'int': 9417} |
| `chromeTabs` | {'int': 9417} |
| `chromeTabsProbedProfiles` | {'int': 9417} |
| `chromeUtilityPssKb` | {'int': 9417} |
| `desktopPssKb` | {'int': 9417} |
| `hostPssKb` | {'int': 9417} |
| `kind` | {'str': 9417} |
| `memAvailableKb` | {'int': 9417} |
| `memTotalKb` | {'int': 9417} |
| `otherPssKb` | {'int': 9417} |
| `processes` | {'int': 9417} |
| `pssFallbackProcesses` | {'int': 9417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 152} |
| `kind` | {'str': 152} |
| `source` | {'str': 152} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
