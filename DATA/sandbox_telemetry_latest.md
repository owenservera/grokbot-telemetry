# sandbox_telemetry_parse — 2026-12-11 02:09:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3982446 lines=8820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8798 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `store_fuse_start` | 4 |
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
| `chromeBrowserPssKb` | {'int': 8798} |
| `chromeGpuPssKb` | {'int': 8798} |
| `chromeOtherPssKb` | {'int': 8798} |
| `chromeProcesses` | {'int': 8798} |
| `chromeProfiles` | {'int': 8798} |
| `chromeRendererMaxPssKb` | {'int': 8798} |
| `chromeRendererPssKb` | {'int': 8798} |
| `chromeRenderers` | {'int': 8798} |
| `chromeTabs` | {'int': 8798} |
| `chromeTabsProbedProfiles` | {'int': 8798} |
| `chromeUtilityPssKb` | {'int': 8798} |
| `desktopPssKb` | {'int': 8798} |
| `hostPssKb` | {'int': 8798} |
| `kind` | {'str': 8798} |
| `memAvailableKb` | {'int': 8798} |
| `memTotalKb` | {'int': 8798} |
| `otherPssKb` | {'int': 8798} |
| `processes` | {'int': 8798} |
| `pssFallbackProcesses` | {'int': 8798} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 4} |
| `kind` | {'str': 4} |
| `source` | {'str': 4} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
