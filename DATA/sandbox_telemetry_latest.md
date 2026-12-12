# sandbox_telemetry_parse — 2026-12-12 01:48:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4398178 lines=9923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9681 |
| `store_fuse_start` | 224 |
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
| `chromeBrowserPssKb` | {'int': 9681} |
| `chromeGpuPssKb` | {'int': 9681} |
| `chromeOtherPssKb` | {'int': 9681} |
| `chromeProcesses` | {'int': 9681} |
| `chromeProfiles` | {'int': 9681} |
| `chromeRendererMaxPssKb` | {'int': 9681} |
| `chromeRendererPssKb` | {'int': 9681} |
| `chromeRenderers` | {'int': 9681} |
| `chromeTabs` | {'int': 9681} |
| `chromeTabsProbedProfiles` | {'int': 9681} |
| `chromeUtilityPssKb` | {'int': 9681} |
| `desktopPssKb` | {'int': 9681} |
| `hostPssKb` | {'int': 9681} |
| `kind` | {'str': 9681} |
| `memAvailableKb` | {'int': 9681} |
| `memTotalKb` | {'int': 9681} |
| `otherPssKb` | {'int': 9681} |
| `processes` | {'int': 9681} |
| `pssFallbackProcesses` | {'int': 9681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 224} |
| `kind` | {'str': 224} |
| `source` | {'str': 224} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
