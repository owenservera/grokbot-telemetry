# sandbox_telemetry_parse — 2026-12-11 11:40:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4155701 lines=9274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9167 |
| `store_fuse_start` | 89 |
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
| `chromeBrowserPssKb` | {'int': 9167} |
| `chromeGpuPssKb` | {'int': 9167} |
| `chromeOtherPssKb` | {'int': 9167} |
| `chromeProcesses` | {'int': 9167} |
| `chromeProfiles` | {'int': 9167} |
| `chromeRendererMaxPssKb` | {'int': 9167} |
| `chromeRendererPssKb` | {'int': 9167} |
| `chromeRenderers` | {'int': 9167} |
| `chromeTabs` | {'int': 9167} |
| `chromeTabsProbedProfiles` | {'int': 9167} |
| `chromeUtilityPssKb` | {'int': 9167} |
| `desktopPssKb` | {'int': 9167} |
| `hostPssKb` | {'int': 9167} |
| `kind` | {'str': 9167} |
| `memAvailableKb` | {'int': 9167} |
| `memTotalKb` | {'int': 9167} |
| `otherPssKb` | {'int': 9167} |
| `processes` | {'int': 9167} |
| `pssFallbackProcesses` | {'int': 9167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 89} |
| `kind` | {'str': 89} |
| `source` | {'str': 89} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
