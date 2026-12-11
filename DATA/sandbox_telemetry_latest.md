# sandbox_telemetry_parse — 2026-12-11 17:51:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4263570 lines=9561
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9396 |
| `store_fuse_start` | 147 |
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
| `chromeBrowserPssKb` | {'int': 9396} |
| `chromeGpuPssKb` | {'int': 9396} |
| `chromeOtherPssKb` | {'int': 9396} |
| `chromeProcesses` | {'int': 9396} |
| `chromeProfiles` | {'int': 9396} |
| `chromeRendererMaxPssKb` | {'int': 9396} |
| `chromeRendererPssKb` | {'int': 9396} |
| `chromeRenderers` | {'int': 9396} |
| `chromeTabs` | {'int': 9396} |
| `chromeTabsProbedProfiles` | {'int': 9396} |
| `chromeUtilityPssKb` | {'int': 9396} |
| `desktopPssKb` | {'int': 9396} |
| `hostPssKb` | {'int': 9396} |
| `kind` | {'str': 9396} |
| `memAvailableKb` | {'int': 9396} |
| `memTotalKb` | {'int': 9396} |
| `otherPssKb` | {'int': 9396} |
| `processes` | {'int': 9396} |
| `pssFallbackProcesses` | {'int': 9396} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 147} |
| `kind` | {'str': 147} |
| `source` | {'str': 147} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
