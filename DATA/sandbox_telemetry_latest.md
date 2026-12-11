# sandbox_telemetry_parse — 2026-12-11 10:17:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4124964 lines=9201
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9100 |
| `store_fuse_start` | 83 |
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
| `chromeBrowserPssKb` | {'int': 9100} |
| `chromeGpuPssKb` | {'int': 9100} |
| `chromeOtherPssKb` | {'int': 9100} |
| `chromeProcesses` | {'int': 9100} |
| `chromeProfiles` | {'int': 9100} |
| `chromeRendererMaxPssKb` | {'int': 9100} |
| `chromeRendererPssKb` | {'int': 9100} |
| `chromeRenderers` | {'int': 9100} |
| `chromeTabs` | {'int': 9100} |
| `chromeTabsProbedProfiles` | {'int': 9100} |
| `chromeUtilityPssKb` | {'int': 9100} |
| `desktopPssKb` | {'int': 9100} |
| `hostPssKb` | {'int': 9100} |
| `kind` | {'str': 9100} |
| `memAvailableKb` | {'int': 9100} |
| `memTotalKb` | {'int': 9100} |
| `otherPssKb` | {'int': 9100} |
| `processes` | {'int': 9100} |
| `pssFallbackProcesses` | {'int': 9100} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 83} |
| `kind` | {'str': 83} |
| `source` | {'str': 83} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
