# sandbox_telemetry_parse — 2026-12-11 21:23:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4327981 lines=9731
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9533 |
| `store_fuse_start` | 180 |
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
| `chromeBrowserPssKb` | {'int': 9533} |
| `chromeGpuPssKb` | {'int': 9533} |
| `chromeOtherPssKb` | {'int': 9533} |
| `chromeProcesses` | {'int': 9533} |
| `chromeProfiles` | {'int': 9533} |
| `chromeRendererMaxPssKb` | {'int': 9533} |
| `chromeRendererPssKb` | {'int': 9533} |
| `chromeRenderers` | {'int': 9533} |
| `chromeTabs` | {'int': 9533} |
| `chromeTabsProbedProfiles` | {'int': 9533} |
| `chromeUtilityPssKb` | {'int': 9533} |
| `desktopPssKb` | {'int': 9533} |
| `hostPssKb` | {'int': 9533} |
| `kind` | {'str': 9533} |
| `memAvailableKb` | {'int': 9533} |
| `memTotalKb` | {'int': 9533} |
| `otherPssKb` | {'int': 9533} |
| `processes` | {'int': 9533} |
| `pssFallbackProcesses` | {'int': 9533} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 180} |
| `kind` | {'str': 180} |
| `source` | {'str': 180} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
