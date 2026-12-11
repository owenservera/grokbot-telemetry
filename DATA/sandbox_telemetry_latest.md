# sandbox_telemetry_parse — 2026-12-11 08:55:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4103188 lines=9142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9054 |
| `store_fuse_start` | 70 |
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
| `chromeBrowserPssKb` | {'int': 9054} |
| `chromeGpuPssKb` | {'int': 9054} |
| `chromeOtherPssKb` | {'int': 9054} |
| `chromeProcesses` | {'int': 9054} |
| `chromeProfiles` | {'int': 9054} |
| `chromeRendererMaxPssKb` | {'int': 9054} |
| `chromeRendererPssKb` | {'int': 9054} |
| `chromeRenderers` | {'int': 9054} |
| `chromeTabs` | {'int': 9054} |
| `chromeTabsProbedProfiles` | {'int': 9054} |
| `chromeUtilityPssKb` | {'int': 9054} |
| `desktopPssKb` | {'int': 9054} |
| `hostPssKb` | {'int': 9054} |
| `kind` | {'str': 9054} |
| `memAvailableKb` | {'int': 9054} |
| `memTotalKb` | {'int': 9054} |
| `otherPssKb` | {'int': 9054} |
| `processes` | {'int': 9054} |
| `pssFallbackProcesses` | {'int': 9054} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 70} |
| `kind` | {'str': 70} |
| `source` | {'str': 70} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
