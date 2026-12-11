# sandbox_telemetry_parse — 2026-12-11 04:04:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4015206 lines=8909
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8867 |
| `store_fuse_start` | 24 |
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
| `chromeBrowserPssKb` | {'int': 8867} |
| `chromeGpuPssKb` | {'int': 8867} |
| `chromeOtherPssKb` | {'int': 8867} |
| `chromeProcesses` | {'int': 8867} |
| `chromeProfiles` | {'int': 8867} |
| `chromeRendererMaxPssKb` | {'int': 8867} |
| `chromeRendererPssKb` | {'int': 8867} |
| `chromeRenderers` | {'int': 8867} |
| `chromeTabs` | {'int': 8867} |
| `chromeTabsProbedProfiles` | {'int': 8867} |
| `chromeUtilityPssKb` | {'int': 8867} |
| `desktopPssKb` | {'int': 8867} |
| `hostPssKb` | {'int': 8867} |
| `kind` | {'str': 8867} |
| `memAvailableKb` | {'int': 8867} |
| `memTotalKb` | {'int': 8867} |
| `otherPssKb` | {'int': 8867} |
| `processes` | {'int': 8867} |
| `pssFallbackProcesses` | {'int': 8867} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 24} |
| `kind` | {'str': 24} |
| `source` | {'str': 24} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
