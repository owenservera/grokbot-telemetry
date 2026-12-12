# sandbox_telemetry_parse — 2026-12-12 03:51:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4429735 lines=10012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9747 |
| `store_fuse_start` | 247 |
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
| `chromeBrowserPssKb` | {'int': 9747} |
| `chromeGpuPssKb` | {'int': 9747} |
| `chromeOtherPssKb` | {'int': 9747} |
| `chromeProcesses` | {'int': 9747} |
| `chromeProfiles` | {'int': 9747} |
| `chromeRendererMaxPssKb` | {'int': 9747} |
| `chromeRendererPssKb` | {'int': 9747} |
| `chromeRenderers` | {'int': 9747} |
| `chromeTabs` | {'int': 9747} |
| `chromeTabsProbedProfiles` | {'int': 9747} |
| `chromeUtilityPssKb` | {'int': 9747} |
| `desktopPssKb` | {'int': 9747} |
| `hostPssKb` | {'int': 9747} |
| `kind` | {'str': 9747} |
| `memAvailableKb` | {'int': 9747} |
| `memTotalKb` | {'int': 9747} |
| `otherPssKb` | {'int': 9747} |
| `processes` | {'int': 9747} |
| `pssFallbackProcesses` | {'int': 9747} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 247} |
| `kind` | {'str': 247} |
| `source` | {'str': 247} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
