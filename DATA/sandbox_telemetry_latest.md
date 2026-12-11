# sandbox_telemetry_parse — 2026-12-11 17:22:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4254230 lines=9537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9376 |
| `store_fuse_start` | 143 |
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
| `chromeBrowserPssKb` | {'int': 9376} |
| `chromeGpuPssKb` | {'int': 9376} |
| `chromeOtherPssKb` | {'int': 9376} |
| `chromeProcesses` | {'int': 9376} |
| `chromeProfiles` | {'int': 9376} |
| `chromeRendererMaxPssKb` | {'int': 9376} |
| `chromeRendererPssKb` | {'int': 9376} |
| `chromeRenderers` | {'int': 9376} |
| `chromeTabs` | {'int': 9376} |
| `chromeTabsProbedProfiles` | {'int': 9376} |
| `chromeUtilityPssKb` | {'int': 9376} |
| `desktopPssKb` | {'int': 9376} |
| `hostPssKb` | {'int': 9376} |
| `kind` | {'str': 9376} |
| `memAvailableKb` | {'int': 9376} |
| `memTotalKb` | {'int': 9376} |
| `otherPssKb` | {'int': 9376} |
| `processes` | {'int': 9376} |
| `pssFallbackProcesses` | {'int': 9376} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 143} |
| `kind` | {'str': 143} |
| `source` | {'str': 143} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
