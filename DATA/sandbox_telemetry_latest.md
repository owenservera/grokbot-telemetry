# sandbox_telemetry_parse — 2026-12-11 08:34:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4098366 lines=9128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9044 |
| `store_fuse_start` | 66 |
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
| `chromeBrowserPssKb` | {'int': 9044} |
| `chromeGpuPssKb` | {'int': 9044} |
| `chromeOtherPssKb` | {'int': 9044} |
| `chromeProcesses` | {'int': 9044} |
| `chromeProfiles` | {'int': 9044} |
| `chromeRendererMaxPssKb` | {'int': 9044} |
| `chromeRendererPssKb` | {'int': 9044} |
| `chromeRenderers` | {'int': 9044} |
| `chromeTabs` | {'int': 9044} |
| `chromeTabsProbedProfiles` | {'int': 9044} |
| `chromeUtilityPssKb` | {'int': 9044} |
| `desktopPssKb` | {'int': 9044} |
| `hostPssKb` | {'int': 9044} |
| `kind` | {'str': 9044} |
| `memAvailableKb` | {'int': 9044} |
| `memTotalKb` | {'int': 9044} |
| `otherPssKb` | {'int': 9044} |
| `processes` | {'int': 9044} |
| `pssFallbackProcesses` | {'int': 9044} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 66} |
| `kind` | {'str': 66} |
| `source` | {'str': 66} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
