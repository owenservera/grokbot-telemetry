# sandbox_telemetry_parse — 2026-12-11 16:08:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4234558 lines=9481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9335 |
| `store_fuse_start` | 128 |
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
| `chromeBrowserPssKb` | {'int': 9335} |
| `chromeGpuPssKb` | {'int': 9335} |
| `chromeOtherPssKb` | {'int': 9335} |
| `chromeProcesses` | {'int': 9335} |
| `chromeProfiles` | {'int': 9335} |
| `chromeRendererMaxPssKb` | {'int': 9335} |
| `chromeRendererPssKb` | {'int': 9335} |
| `chromeRenderers` | {'int': 9335} |
| `chromeTabs` | {'int': 9335} |
| `chromeTabsProbedProfiles` | {'int': 9335} |
| `chromeUtilityPssKb` | {'int': 9335} |
| `desktopPssKb` | {'int': 9335} |
| `hostPssKb` | {'int': 9335} |
| `kind` | {'str': 9335} |
| `memAvailableKb` | {'int': 9335} |
| `memTotalKb` | {'int': 9335} |
| `otherPssKb` | {'int': 9335} |
| `processes` | {'int': 9335} |
| `pssFallbackProcesses` | {'int': 9335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 128} |
| `kind` | {'str': 128} |
| `source` | {'str': 128} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
