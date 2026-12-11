# sandbox_telemetry_parse — 2026-12-11 22:34:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4347337 lines=9783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9574 |
| `store_fuse_start` | 191 |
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
| `chromeBrowserPssKb` | {'int': 9574} |
| `chromeGpuPssKb` | {'int': 9574} |
| `chromeOtherPssKb` | {'int': 9574} |
| `chromeProcesses` | {'int': 9574} |
| `chromeProfiles` | {'int': 9574} |
| `chromeRendererMaxPssKb` | {'int': 9574} |
| `chromeRendererPssKb` | {'int': 9574} |
| `chromeRenderers` | {'int': 9574} |
| `chromeTabs` | {'int': 9574} |
| `chromeTabsProbedProfiles` | {'int': 9574} |
| `chromeUtilityPssKb` | {'int': 9574} |
| `desktopPssKb` | {'int': 9574} |
| `hostPssKb` | {'int': 9574} |
| `kind` | {'str': 9574} |
| `memAvailableKb` | {'int': 9574} |
| `memTotalKb` | {'int': 9574} |
| `otherPssKb` | {'int': 9574} |
| `processes` | {'int': 9574} |
| `pssFallbackProcesses` | {'int': 9574} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 191} |
| `kind` | {'str': 191} |
| `source` | {'str': 191} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
