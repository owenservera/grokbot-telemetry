# sandbox_telemetry_parse — 2026-12-11 14:41:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4206396 lines=9412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9274 |
| `store_fuse_start` | 120 |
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
| `chromeBrowserPssKb` | {'int': 9274} |
| `chromeGpuPssKb` | {'int': 9274} |
| `chromeOtherPssKb` | {'int': 9274} |
| `chromeProcesses` | {'int': 9274} |
| `chromeProfiles` | {'int': 9274} |
| `chromeRendererMaxPssKb` | {'int': 9274} |
| `chromeRendererPssKb` | {'int': 9274} |
| `chromeRenderers` | {'int': 9274} |
| `chromeTabs` | {'int': 9274} |
| `chromeTabsProbedProfiles` | {'int': 9274} |
| `chromeUtilityPssKb` | {'int': 9274} |
| `desktopPssKb` | {'int': 9274} |
| `hostPssKb` | {'int': 9274} |
| `kind` | {'str': 9274} |
| `memAvailableKb` | {'int': 9274} |
| `memTotalKb` | {'int': 9274} |
| `otherPssKb` | {'int': 9274} |
| `processes` | {'int': 9274} |
| `pssFallbackProcesses` | {'int': 9274} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 120} |
| `kind` | {'str': 120} |
| `source` | {'str': 120} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
