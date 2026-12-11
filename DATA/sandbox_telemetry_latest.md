# sandbox_telemetry_parse — 2026-12-11 07:57:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4088424 lines=9101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9023 |
| `store_fuse_start` | 60 |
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
| `chromeBrowserPssKb` | {'int': 9023} |
| `chromeGpuPssKb` | {'int': 9023} |
| `chromeOtherPssKb` | {'int': 9023} |
| `chromeProcesses` | {'int': 9023} |
| `chromeProfiles` | {'int': 9023} |
| `chromeRendererMaxPssKb` | {'int': 9023} |
| `chromeRendererPssKb` | {'int': 9023} |
| `chromeRenderers` | {'int': 9023} |
| `chromeTabs` | {'int': 9023} |
| `chromeTabsProbedProfiles` | {'int': 9023} |
| `chromeUtilityPssKb` | {'int': 9023} |
| `desktopPssKb` | {'int': 9023} |
| `hostPssKb` | {'int': 9023} |
| `kind` | {'str': 9023} |
| `memAvailableKb` | {'int': 9023} |
| `memTotalKb` | {'int': 9023} |
| `otherPssKb` | {'int': 9023} |
| `processes` | {'int': 9023} |
| `pssFallbackProcesses` | {'int': 9023} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 60} |
| `kind` | {'str': 60} |
| `source` | {'str': 60} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
