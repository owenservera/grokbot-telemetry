# sandbox_telemetry_parse — 2026-12-11 16:33:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4241724 lines=9501
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9350 |
| `store_fuse_start` | 133 |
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
| `chromeBrowserPssKb` | {'int': 9350} |
| `chromeGpuPssKb` | {'int': 9350} |
| `chromeOtherPssKb` | {'int': 9350} |
| `chromeProcesses` | {'int': 9350} |
| `chromeProfiles` | {'int': 9350} |
| `chromeRendererMaxPssKb` | {'int': 9350} |
| `chromeRendererPssKb` | {'int': 9350} |
| `chromeRenderers` | {'int': 9350} |
| `chromeTabs` | {'int': 9350} |
| `chromeTabsProbedProfiles` | {'int': 9350} |
| `chromeUtilityPssKb` | {'int': 9350} |
| `desktopPssKb` | {'int': 9350} |
| `hostPssKb` | {'int': 9350} |
| `kind` | {'str': 9350} |
| `memAvailableKb` | {'int': 9350} |
| `memTotalKb` | {'int': 9350} |
| `otherPssKb` | {'int': 9350} |
| `processes` | {'int': 9350} |
| `pssFallbackProcesses` | {'int': 9350} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 133} |
| `kind` | {'str': 133} |
| `source` | {'str': 133} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
