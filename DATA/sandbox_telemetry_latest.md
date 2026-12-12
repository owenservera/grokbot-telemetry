# sandbox_telemetry_parse — 2026-12-12 11:38:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4564277 lines=10378
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10031 |
| `store_fuse_start` | 329 |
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
| `chromeBrowserPssKb` | {'int': 10031} |
| `chromeGpuPssKb` | {'int': 10031} |
| `chromeOtherPssKb` | {'int': 10031} |
| `chromeProcesses` | {'int': 10031} |
| `chromeProfiles` | {'int': 10031} |
| `chromeRendererMaxPssKb` | {'int': 10031} |
| `chromeRendererPssKb` | {'int': 10031} |
| `chromeRenderers` | {'int': 10031} |
| `chromeTabs` | {'int': 10031} |
| `chromeTabsProbedProfiles` | {'int': 10031} |
| `chromeUtilityPssKb` | {'int': 10031} |
| `desktopPssKb` | {'int': 10031} |
| `hostPssKb` | {'int': 10031} |
| `kind` | {'str': 10031} |
| `memAvailableKb` | {'int': 10031} |
| `memTotalKb` | {'int': 10031} |
| `otherPssKb` | {'int': 10031} |
| `processes` | {'int': 10031} |
| `pssFallbackProcesses` | {'int': 10031} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 329} |
| `kind` | {'str': 329} |
| `source` | {'str': 329} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
