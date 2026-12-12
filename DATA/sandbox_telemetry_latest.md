# sandbox_telemetry_parse — 2026-12-12 14:17:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4608798 lines=10499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10125 |
| `store_fuse_start` | 356 |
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
| `chromeBrowserPssKb` | {'int': 10125} |
| `chromeGpuPssKb` | {'int': 10125} |
| `chromeOtherPssKb` | {'int': 10125} |
| `chromeProcesses` | {'int': 10125} |
| `chromeProfiles` | {'int': 10125} |
| `chromeRendererMaxPssKb` | {'int': 10125} |
| `chromeRendererPssKb` | {'int': 10125} |
| `chromeRenderers` | {'int': 10125} |
| `chromeTabs` | {'int': 10125} |
| `chromeTabsProbedProfiles` | {'int': 10125} |
| `chromeUtilityPssKb` | {'int': 10125} |
| `desktopPssKb` | {'int': 10125} |
| `hostPssKb` | {'int': 10125} |
| `kind` | {'str': 10125} |
| `memAvailableKb` | {'int': 10125} |
| `memTotalKb` | {'int': 10125} |
| `otherPssKb` | {'int': 10125} |
| `processes` | {'int': 10125} |
| `pssFallbackProcesses` | {'int': 10125} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 356} |
| `kind` | {'str': 356} |
| `source` | {'str': 356} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
