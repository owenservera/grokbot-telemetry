# sandbox_telemetry_parse — 2026-12-11 15:04:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4213775 lines=9430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9290 |
| `store_fuse_start` | 122 |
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
| `chromeBrowserPssKb` | {'int': 9290} |
| `chromeGpuPssKb` | {'int': 9290} |
| `chromeOtherPssKb` | {'int': 9290} |
| `chromeProcesses` | {'int': 9290} |
| `chromeProfiles` | {'int': 9290} |
| `chromeRendererMaxPssKb` | {'int': 9290} |
| `chromeRendererPssKb` | {'int': 9290} |
| `chromeRenderers` | {'int': 9290} |
| `chromeTabs` | {'int': 9290} |
| `chromeTabsProbedProfiles` | {'int': 9290} |
| `chromeUtilityPssKb` | {'int': 9290} |
| `desktopPssKb` | {'int': 9290} |
| `hostPssKb` | {'int': 9290} |
| `kind` | {'str': 9290} |
| `memAvailableKb` | {'int': 9290} |
| `memTotalKb` | {'int': 9290} |
| `otherPssKb` | {'int': 9290} |
| `processes` | {'int': 9290} |
| `pssFallbackProcesses` | {'int': 9290} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 122} |
| `kind` | {'str': 122} |
| `source` | {'str': 122} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
