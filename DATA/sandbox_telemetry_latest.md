# sandbox_telemetry_parse — 2026-12-11 10:36:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4132348 lines=9219
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9116 |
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
| `chromeBrowserPssKb` | {'int': 9116} |
| `chromeGpuPssKb` | {'int': 9116} |
| `chromeOtherPssKb` | {'int': 9116} |
| `chromeProcesses` | {'int': 9116} |
| `chromeProfiles` | {'int': 9116} |
| `chromeRendererMaxPssKb` | {'int': 9116} |
| `chromeRendererPssKb` | {'int': 9116} |
| `chromeRenderers` | {'int': 9116} |
| `chromeTabs` | {'int': 9116} |
| `chromeTabsProbedProfiles` | {'int': 9116} |
| `chromeUtilityPssKb` | {'int': 9116} |
| `desktopPssKb` | {'int': 9116} |
| `hostPssKb` | {'int': 9116} |
| `kind` | {'str': 9116} |
| `memAvailableKb` | {'int': 9116} |
| `memTotalKb` | {'int': 9116} |
| `otherPssKb` | {'int': 9116} |
| `processes` | {'int': 9116} |
| `pssFallbackProcesses` | {'int': 9116} |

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
