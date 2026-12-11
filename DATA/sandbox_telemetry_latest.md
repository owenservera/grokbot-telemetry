# sandbox_telemetry_parse — 2026-12-11 14:51:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4208731 lines=9418
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9279 |
| `store_fuse_start` | 121 |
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
| `chromeBrowserPssKb` | {'int': 9279} |
| `chromeGpuPssKb` | {'int': 9279} |
| `chromeOtherPssKb` | {'int': 9279} |
| `chromeProcesses` | {'int': 9279} |
| `chromeProfiles` | {'int': 9279} |
| `chromeRendererMaxPssKb` | {'int': 9279} |
| `chromeRendererPssKb` | {'int': 9279} |
| `chromeRenderers` | {'int': 9279} |
| `chromeTabs` | {'int': 9279} |
| `chromeTabsProbedProfiles` | {'int': 9279} |
| `chromeUtilityPssKb` | {'int': 9279} |
| `desktopPssKb` | {'int': 9279} |
| `hostPssKb` | {'int': 9279} |
| `kind` | {'str': 9279} |
| `memAvailableKb` | {'int': 9279} |
| `memTotalKb` | {'int': 9279} |
| `otherPssKb` | {'int': 9279} |
| `processes` | {'int': 9279} |
| `pssFallbackProcesses` | {'int': 9279} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 121} |
| `kind` | {'str': 121} |
| `source` | {'str': 121} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
