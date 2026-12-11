# sandbox_telemetry_parse — 2026-12-11 03:05:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3999888 lines=8866
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8835 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 13 |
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
| `chromeBrowserPssKb` | {'int': 8835} |
| `chromeGpuPssKb` | {'int': 8835} |
| `chromeOtherPssKb` | {'int': 8835} |
| `chromeProcesses` | {'int': 8835} |
| `chromeProfiles` | {'int': 8835} |
| `chromeRendererMaxPssKb` | {'int': 8835} |
| `chromeRendererPssKb` | {'int': 8835} |
| `chromeRenderers` | {'int': 8835} |
| `chromeTabs` | {'int': 8835} |
| `chromeTabsProbedProfiles` | {'int': 8835} |
| `chromeUtilityPssKb` | {'int': 8835} |
| `desktopPssKb` | {'int': 8835} |
| `hostPssKb` | {'int': 8835} |
| `kind` | {'str': 8835} |
| `memAvailableKb` | {'int': 8835} |
| `memTotalKb` | {'int': 8835} |
| `otherPssKb` | {'int': 8835} |
| `processes` | {'int': 8835} |
| `pssFallbackProcesses` | {'int': 8835} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 13} |
| `kind` | {'str': 13} |
| `source` | {'str': 13} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
