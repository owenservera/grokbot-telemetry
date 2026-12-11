# sandbox_telemetry_parse — 2026-12-11 13:14:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4180562 lines=9344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9219 |
| `store_fuse_start` | 107 |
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
| `chromeBrowserPssKb` | {'int': 9219} |
| `chromeGpuPssKb` | {'int': 9219} |
| `chromeOtherPssKb` | {'int': 9219} |
| `chromeProcesses` | {'int': 9219} |
| `chromeProfiles` | {'int': 9219} |
| `chromeRendererMaxPssKb` | {'int': 9219} |
| `chromeRendererPssKb` | {'int': 9219} |
| `chromeRenderers` | {'int': 9219} |
| `chromeTabs` | {'int': 9219} |
| `chromeTabsProbedProfiles` | {'int': 9219} |
| `chromeUtilityPssKb` | {'int': 9219} |
| `desktopPssKb` | {'int': 9219} |
| `hostPssKb` | {'int': 9219} |
| `kind` | {'str': 9219} |
| `memAvailableKb` | {'int': 9219} |
| `memTotalKb` | {'int': 9219} |
| `otherPssKb` | {'int': 9219} |
| `processes` | {'int': 9219} |
| `pssFallbackProcesses` | {'int': 9219} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 107} |
| `kind` | {'str': 107} |
| `source` | {'str': 107} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
