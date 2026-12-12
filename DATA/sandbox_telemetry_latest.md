# sandbox_telemetry_parse — 2026-12-12 13:16:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4593584 lines=10457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10093 |
| `store_fuse_start` | 346 |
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
| `chromeBrowserPssKb` | {'int': 10093} |
| `chromeGpuPssKb` | {'int': 10093} |
| `chromeOtherPssKb` | {'int': 10093} |
| `chromeProcesses` | {'int': 10093} |
| `chromeProfiles` | {'int': 10093} |
| `chromeRendererMaxPssKb` | {'int': 10093} |
| `chromeRendererPssKb` | {'int': 10093} |
| `chromeRenderers` | {'int': 10093} |
| `chromeTabs` | {'int': 10093} |
| `chromeTabsProbedProfiles` | {'int': 10093} |
| `chromeUtilityPssKb` | {'int': 10093} |
| `desktopPssKb` | {'int': 10093} |
| `hostPssKb` | {'int': 10093} |
| `kind` | {'str': 10093} |
| `memAvailableKb` | {'int': 10093} |
| `memTotalKb` | {'int': 10093} |
| `otherPssKb` | {'int': 10093} |
| `processes` | {'int': 10093} |
| `pssFallbackProcesses` | {'int': 10093} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 346} |
| `kind` | {'str': 346} |
| `source` | {'str': 346} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
