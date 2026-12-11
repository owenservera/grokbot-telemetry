# sandbox_telemetry_parse — 2026-12-11 18:03:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4265982 lines=9568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9401 |
| `store_fuse_start` | 149 |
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
| `chromeBrowserPssKb` | {'int': 9401} |
| `chromeGpuPssKb` | {'int': 9401} |
| `chromeOtherPssKb` | {'int': 9401} |
| `chromeProcesses` | {'int': 9401} |
| `chromeProfiles` | {'int': 9401} |
| `chromeRendererMaxPssKb` | {'int': 9401} |
| `chromeRendererPssKb` | {'int': 9401} |
| `chromeRenderers` | {'int': 9401} |
| `chromeTabs` | {'int': 9401} |
| `chromeTabsProbedProfiles` | {'int': 9401} |
| `chromeUtilityPssKb` | {'int': 9401} |
| `desktopPssKb` | {'int': 9401} |
| `hostPssKb` | {'int': 9401} |
| `kind` | {'str': 9401} |
| `memAvailableKb` | {'int': 9401} |
| `memTotalKb` | {'int': 9401} |
| `otherPssKb` | {'int': 9401} |
| `processes` | {'int': 9401} |
| `pssFallbackProcesses` | {'int': 9401} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 149} |
| `kind` | {'str': 149} |
| `source` | {'str': 149} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
