# sandbox_telemetry_parse — 2026-12-11 15:14:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4216187 lines=9437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9295 |
| `store_fuse_start` | 124 |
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
| `chromeBrowserPssKb` | {'int': 9295} |
| `chromeGpuPssKb` | {'int': 9295} |
| `chromeOtherPssKb` | {'int': 9295} |
| `chromeProcesses` | {'int': 9295} |
| `chromeProfiles` | {'int': 9295} |
| `chromeRendererMaxPssKb` | {'int': 9295} |
| `chromeRendererPssKb` | {'int': 9295} |
| `chromeRenderers` | {'int': 9295} |
| `chromeTabs` | {'int': 9295} |
| `chromeTabsProbedProfiles` | {'int': 9295} |
| `chromeUtilityPssKb` | {'int': 9295} |
| `desktopPssKb` | {'int': 9295} |
| `hostPssKb` | {'int': 9295} |
| `kind` | {'str': 9295} |
| `memAvailableKb` | {'int': 9295} |
| `memTotalKb` | {'int': 9295} |
| `otherPssKb` | {'int': 9295} |
| `processes` | {'int': 9295} |
| `pssFallbackProcesses` | {'int': 9295} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 124} |
| `kind` | {'str': 124} |
| `source` | {'str': 124} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
