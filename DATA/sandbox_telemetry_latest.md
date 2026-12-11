# sandbox_telemetry_parse — 2026-12-11 19:18:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4290399 lines=9632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9453 |
| `store_fuse_start` | 161 |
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
| `chromeBrowserPssKb` | {'int': 9453} |
| `chromeGpuPssKb` | {'int': 9453} |
| `chromeOtherPssKb` | {'int': 9453} |
| `chromeProcesses` | {'int': 9453} |
| `chromeProfiles` | {'int': 9453} |
| `chromeRendererMaxPssKb` | {'int': 9453} |
| `chromeRendererPssKb` | {'int': 9453} |
| `chromeRenderers` | {'int': 9453} |
| `chromeTabs` | {'int': 9453} |
| `chromeTabsProbedProfiles` | {'int': 9453} |
| `chromeUtilityPssKb` | {'int': 9453} |
| `desktopPssKb` | {'int': 9453} |
| `hostPssKb` | {'int': 9453} |
| `kind` | {'str': 9453} |
| `memAvailableKb` | {'int': 9453} |
| `memTotalKb` | {'int': 9453} |
| `otherPssKb` | {'int': 9453} |
| `processes` | {'int': 9453} |
| `pssFallbackProcesses` | {'int': 9453} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 161} |
| `kind` | {'str': 161} |
| `source` | {'str': 161} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
