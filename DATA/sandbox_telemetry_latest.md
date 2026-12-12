# sandbox_telemetry_parse — 2026-12-12 02:52:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4414373 lines=9968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9715 |
| `store_fuse_start` | 235 |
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
| `chromeBrowserPssKb` | {'int': 9715} |
| `chromeGpuPssKb` | {'int': 9715} |
| `chromeOtherPssKb` | {'int': 9715} |
| `chromeProcesses` | {'int': 9715} |
| `chromeProfiles` | {'int': 9715} |
| `chromeRendererMaxPssKb` | {'int': 9715} |
| `chromeRendererPssKb` | {'int': 9715} |
| `chromeRenderers` | {'int': 9715} |
| `chromeTabs` | {'int': 9715} |
| `chromeTabsProbedProfiles` | {'int': 9715} |
| `chromeUtilityPssKb` | {'int': 9715} |
| `desktopPssKb` | {'int': 9715} |
| `hostPssKb` | {'int': 9715} |
| `kind` | {'str': 9715} |
| `memAvailableKb` | {'int': 9715} |
| `memTotalKb` | {'int': 9715} |
| `otherPssKb` | {'int': 9715} |
| `processes` | {'int': 9715} |
| `pssFallbackProcesses` | {'int': 9715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 235} |
| `kind` | {'str': 235} |
| `source` | {'str': 235} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
