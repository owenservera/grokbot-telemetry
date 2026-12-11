# sandbox_telemetry_parse — 2026-12-11 09:40:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4115470 lines=9175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9080 |
| `store_fuse_start` | 77 |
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
| `chromeBrowserPssKb` | {'int': 9080} |
| `chromeGpuPssKb` | {'int': 9080} |
| `chromeOtherPssKb` | {'int': 9080} |
| `chromeProcesses` | {'int': 9080} |
| `chromeProfiles` | {'int': 9080} |
| `chromeRendererMaxPssKb` | {'int': 9080} |
| `chromeRendererPssKb` | {'int': 9080} |
| `chromeRenderers` | {'int': 9080} |
| `chromeTabs` | {'int': 9080} |
| `chromeTabsProbedProfiles` | {'int': 9080} |
| `chromeUtilityPssKb` | {'int': 9080} |
| `desktopPssKb` | {'int': 9080} |
| `hostPssKb` | {'int': 9080} |
| `kind` | {'str': 9080} |
| `memAvailableKb` | {'int': 9080} |
| `memTotalKb` | {'int': 9080} |
| `otherPssKb` | {'int': 9080} |
| `processes` | {'int': 9080} |
| `pssFallbackProcesses` | {'int': 9080} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 77} |
| `kind` | {'str': 77} |
| `source` | {'str': 77} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
