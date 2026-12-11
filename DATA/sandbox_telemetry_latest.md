# sandbox_telemetry_parse — 2026-12-11 14:22:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4199466 lines=9395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9259 |
| `store_fuse_start` | 118 |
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
| `chromeBrowserPssKb` | {'int': 9259} |
| `chromeGpuPssKb` | {'int': 9259} |
| `chromeOtherPssKb` | {'int': 9259} |
| `chromeProcesses` | {'int': 9259} |
| `chromeProfiles` | {'int': 9259} |
| `chromeRendererMaxPssKb` | {'int': 9259} |
| `chromeRendererPssKb` | {'int': 9259} |
| `chromeRenderers` | {'int': 9259} |
| `chromeTabs` | {'int': 9259} |
| `chromeTabsProbedProfiles` | {'int': 9259} |
| `chromeUtilityPssKb` | {'int': 9259} |
| `desktopPssKb` | {'int': 9259} |
| `hostPssKb` | {'int': 9259} |
| `kind` | {'str': 9259} |
| `memAvailableKb` | {'int': 9259} |
| `memTotalKb` | {'int': 9259} |
| `otherPssKb` | {'int': 9259} |
| `processes` | {'int': 9259} |
| `pssFallbackProcesses` | {'int': 9259} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 118} |
| `kind` | {'str': 118} |
| `source` | {'str': 118} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
