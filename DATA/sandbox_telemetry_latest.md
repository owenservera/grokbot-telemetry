# sandbox_telemetry_parse — 2026-12-11 02:20:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3985844 lines=8830
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8805 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 7 |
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
| `chromeBrowserPssKb` | {'int': 8805} |
| `chromeGpuPssKb` | {'int': 8805} |
| `chromeOtherPssKb` | {'int': 8805} |
| `chromeProcesses` | {'int': 8805} |
| `chromeProfiles` | {'int': 8805} |
| `chromeRendererMaxPssKb` | {'int': 8805} |
| `chromeRendererPssKb` | {'int': 8805} |
| `chromeRenderers` | {'int': 8805} |
| `chromeTabs` | {'int': 8805} |
| `chromeTabsProbedProfiles` | {'int': 8805} |
| `chromeUtilityPssKb` | {'int': 8805} |
| `desktopPssKb` | {'int': 8805} |
| `hostPssKb` | {'int': 8805} |
| `kind` | {'str': 8805} |
| `memAvailableKb` | {'int': 8805} |
| `memTotalKb` | {'int': 8805} |
| `otherPssKb` | {'int': 8805} |
| `processes` | {'int': 8805} |
| `pssFallbackProcesses` | {'int': 8805} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 7} |
| `kind` | {'str': 7} |
| `source` | {'str': 7} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
