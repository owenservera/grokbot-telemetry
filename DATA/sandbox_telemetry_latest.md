# sandbox_telemetry_parse — 2026-12-12 08:32:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4507553 lines=10225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9911 |
| `store_fuse_start` | 296 |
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
| `chromeBrowserPssKb` | {'int': 9911} |
| `chromeGpuPssKb` | {'int': 9911} |
| `chromeOtherPssKb` | {'int': 9911} |
| `chromeProcesses` | {'int': 9911} |
| `chromeProfiles` | {'int': 9911} |
| `chromeRendererMaxPssKb` | {'int': 9911} |
| `chromeRendererPssKb` | {'int': 9911} |
| `chromeRenderers` | {'int': 9911} |
| `chromeTabs` | {'int': 9911} |
| `chromeTabsProbedProfiles` | {'int': 9911} |
| `chromeUtilityPssKb` | {'int': 9911} |
| `desktopPssKb` | {'int': 9911} |
| `hostPssKb` | {'int': 9911} |
| `kind` | {'str': 9911} |
| `memAvailableKb` | {'int': 9911} |
| `memTotalKb` | {'int': 9911} |
| `otherPssKb` | {'int': 9911} |
| `processes` | {'int': 9911} |
| `pssFallbackProcesses` | {'int': 9911} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 296} |
| `kind` | {'str': 296} |
| `source` | {'str': 296} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
