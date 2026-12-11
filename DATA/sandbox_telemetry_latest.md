# sandbox_telemetry_parse — 2026-12-11 16:25:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4239384 lines=9495
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9345 |
| `store_fuse_start` | 132 |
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
| `chromeBrowserPssKb` | {'int': 9345} |
| `chromeGpuPssKb` | {'int': 9345} |
| `chromeOtherPssKb` | {'int': 9345} |
| `chromeProcesses` | {'int': 9345} |
| `chromeProfiles` | {'int': 9345} |
| `chromeRendererMaxPssKb` | {'int': 9345} |
| `chromeRendererPssKb` | {'int': 9345} |
| `chromeRenderers` | {'int': 9345} |
| `chromeTabs` | {'int': 9345} |
| `chromeTabsProbedProfiles` | {'int': 9345} |
| `chromeUtilityPssKb` | {'int': 9345} |
| `desktopPssKb` | {'int': 9345} |
| `hostPssKb` | {'int': 9345} |
| `kind` | {'str': 9345} |
| `memAvailableKb` | {'int': 9345} |
| `memTotalKb` | {'int': 9345} |
| `otherPssKb` | {'int': 9345} |
| `processes` | {'int': 9345} |
| `pssFallbackProcesses` | {'int': 9345} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 132} |
| `kind` | {'str': 132} |
| `source` | {'str': 132} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
