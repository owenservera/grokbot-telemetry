# sandbox_telemetry_parse — 2026-12-11 22:04:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4340256 lines=9764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9559 |
| `store_fuse_start` | 187 |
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
| `chromeBrowserPssKb` | {'int': 9559} |
| `chromeGpuPssKb` | {'int': 9559} |
| `chromeOtherPssKb` | {'int': 9559} |
| `chromeProcesses` | {'int': 9559} |
| `chromeProfiles` | {'int': 9559} |
| `chromeRendererMaxPssKb` | {'int': 9559} |
| `chromeRendererPssKb` | {'int': 9559} |
| `chromeRenderers` | {'int': 9559} |
| `chromeTabs` | {'int': 9559} |
| `chromeTabsProbedProfiles` | {'int': 9559} |
| `chromeUtilityPssKb` | {'int': 9559} |
| `desktopPssKb` | {'int': 9559} |
| `hostPssKb` | {'int': 9559} |
| `kind` | {'str': 9559} |
| `memAvailableKb` | {'int': 9559} |
| `memTotalKb` | {'int': 9559} |
| `otherPssKb` | {'int': 9559} |
| `processes` | {'int': 9559} |
| `pssFallbackProcesses` | {'int': 9559} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 187} |
| `kind` | {'str': 187} |
| `source` | {'str': 187} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
