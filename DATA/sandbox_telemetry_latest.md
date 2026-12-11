# sandbox_telemetry_parse — 2026-12-11 10:26:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4127376 lines=9208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9105 |
| `store_fuse_start` | 85 |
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
| `chromeBrowserPssKb` | {'int': 9105} |
| `chromeGpuPssKb` | {'int': 9105} |
| `chromeOtherPssKb` | {'int': 9105} |
| `chromeProcesses` | {'int': 9105} |
| `chromeProfiles` | {'int': 9105} |
| `chromeRendererMaxPssKb` | {'int': 9105} |
| `chromeRendererPssKb` | {'int': 9105} |
| `chromeRenderers` | {'int': 9105} |
| `chromeTabs` | {'int': 9105} |
| `chromeTabsProbedProfiles` | {'int': 9105} |
| `chromeUtilityPssKb` | {'int': 9105} |
| `desktopPssKb` | {'int': 9105} |
| `hostPssKb` | {'int': 9105} |
| `kind` | {'str': 9105} |
| `memAvailableKb` | {'int': 9105} |
| `memTotalKb` | {'int': 9105} |
| `otherPssKb` | {'int': 9105} |
| `processes` | {'int': 9105} |
| `pssFallbackProcesses` | {'int': 9105} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 85} |
| `kind` | {'str': 85} |
| `source` | {'str': 85} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
