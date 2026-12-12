# sandbox_telemetry_parse — 2026-12-12 15:58:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4639904 lines=10582
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10191 |
| `store_fuse_start` | 373 |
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
| `chromeBrowserPssKb` | {'int': 10191} |
| `chromeGpuPssKb` | {'int': 10191} |
| `chromeOtherPssKb` | {'int': 10191} |
| `chromeProcesses` | {'int': 10191} |
| `chromeProfiles` | {'int': 10191} |
| `chromeRendererMaxPssKb` | {'int': 10191} |
| `chromeRendererPssKb` | {'int': 10191} |
| `chromeRenderers` | {'int': 10191} |
| `chromeTabs` | {'int': 10191} |
| `chromeTabsProbedProfiles` | {'int': 10191} |
| `chromeUtilityPssKb` | {'int': 10191} |
| `desktopPssKb` | {'int': 10191} |
| `hostPssKb` | {'int': 10191} |
| `kind` | {'str': 10191} |
| `memAvailableKb` | {'int': 10191} |
| `memTotalKb` | {'int': 10191} |
| `otherPssKb` | {'int': 10191} |
| `processes` | {'int': 10191} |
| `pssFallbackProcesses` | {'int': 10191} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 373} |
| `kind` | {'str': 373} |
| `source` | {'str': 373} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
