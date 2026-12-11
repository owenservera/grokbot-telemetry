# sandbox_telemetry_parse — 2026-12-11 02:12:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3982975 lines=8822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8799 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 5 |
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
| `chromeBrowserPssKb` | {'int': 8799} |
| `chromeGpuPssKb` | {'int': 8799} |
| `chromeOtherPssKb` | {'int': 8799} |
| `chromeProcesses` | {'int': 8799} |
| `chromeProfiles` | {'int': 8799} |
| `chromeRendererMaxPssKb` | {'int': 8799} |
| `chromeRendererPssKb` | {'int': 8799} |
| `chromeRenderers` | {'int': 8799} |
| `chromeTabs` | {'int': 8799} |
| `chromeTabsProbedProfiles` | {'int': 8799} |
| `chromeUtilityPssKb` | {'int': 8799} |
| `desktopPssKb` | {'int': 8799} |
| `hostPssKb` | {'int': 8799} |
| `kind` | {'str': 8799} |
| `memAvailableKb` | {'int': 8799} |
| `memTotalKb` | {'int': 8799} |
| `otherPssKb` | {'int': 8799} |
| `processes` | {'int': 8799} |
| `pssFallbackProcesses` | {'int': 8799} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 5} |
| `kind` | {'str': 5} |
| `source` | {'str': 5} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
