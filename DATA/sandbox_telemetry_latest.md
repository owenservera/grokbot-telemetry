# sandbox_telemetry_parse — 2026-12-11 23:21:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4359616 lines=9816
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9600 |
| `store_fuse_start` | 198 |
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
| `chromeBrowserPssKb` | {'int': 9600} |
| `chromeGpuPssKb` | {'int': 9600} |
| `chromeOtherPssKb` | {'int': 9600} |
| `chromeProcesses` | {'int': 9600} |
| `chromeProfiles` | {'int': 9600} |
| `chromeRendererMaxPssKb` | {'int': 9600} |
| `chromeRendererPssKb` | {'int': 9600} |
| `chromeRenderers` | {'int': 9600} |
| `chromeTabs` | {'int': 9600} |
| `chromeTabsProbedProfiles` | {'int': 9600} |
| `chromeUtilityPssKb` | {'int': 9600} |
| `desktopPssKb` | {'int': 9600} |
| `hostPssKb` | {'int': 9600} |
| `kind` | {'str': 9600} |
| `memAvailableKb` | {'int': 9600} |
| `memTotalKb` | {'int': 9600} |
| `otherPssKb` | {'int': 9600} |
| `processes` | {'int': 9600} |
| `pssFallbackProcesses` | {'int': 9600} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 198} |
| `kind` | {'str': 198} |
| `source` | {'str': 198} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
