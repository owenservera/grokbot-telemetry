# sandbox_telemetry_parse — 2026-12-11 07:05:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4074339 lines=9064
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8993 |
| `store_fuse_start` | 53 |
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
| `chromeBrowserPssKb` | {'int': 8993} |
| `chromeGpuPssKb` | {'int': 8993} |
| `chromeOtherPssKb` | {'int': 8993} |
| `chromeProcesses` | {'int': 8993} |
| `chromeProfiles` | {'int': 8993} |
| `chromeRendererMaxPssKb` | {'int': 8993} |
| `chromeRendererPssKb` | {'int': 8993} |
| `chromeRenderers` | {'int': 8993} |
| `chromeTabs` | {'int': 8993} |
| `chromeTabsProbedProfiles` | {'int': 8993} |
| `chromeUtilityPssKb` | {'int': 8993} |
| `desktopPssKb` | {'int': 8993} |
| `hostPssKb` | {'int': 8993} |
| `kind` | {'str': 8993} |
| `memAvailableKb` | {'int': 8993} |
| `memTotalKb` | {'int': 8993} |
| `otherPssKb` | {'int': 8993} |
| `processes` | {'int': 8993} |
| `pssFallbackProcesses` | {'int': 8993} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 53} |
| `kind` | {'str': 53} |
| `source` | {'str': 53} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
