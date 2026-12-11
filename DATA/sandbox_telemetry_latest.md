# sandbox_telemetry_parse — 2026-12-11 13:48:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4188246 lines=9365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9234 |
| `store_fuse_start` | 113 |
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
| `chromeBrowserPssKb` | {'int': 9234} |
| `chromeGpuPssKb` | {'int': 9234} |
| `chromeOtherPssKb` | {'int': 9234} |
| `chromeProcesses` | {'int': 9234} |
| `chromeProfiles` | {'int': 9234} |
| `chromeRendererMaxPssKb` | {'int': 9234} |
| `chromeRendererPssKb` | {'int': 9234} |
| `chromeRenderers` | {'int': 9234} |
| `chromeTabs` | {'int': 9234} |
| `chromeTabsProbedProfiles` | {'int': 9234} |
| `chromeUtilityPssKb` | {'int': 9234} |
| `desktopPssKb` | {'int': 9234} |
| `hostPssKb` | {'int': 9234} |
| `kind` | {'str': 9234} |
| `memAvailableKb` | {'int': 9234} |
| `memTotalKb` | {'int': 9234} |
| `otherPssKb` | {'int': 9234} |
| `processes` | {'int': 9234} |
| `pssFallbackProcesses` | {'int': 9234} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 113} |
| `kind` | {'str': 113} |
| `source` | {'str': 113} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
