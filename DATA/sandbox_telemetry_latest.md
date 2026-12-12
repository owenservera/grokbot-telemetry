# sandbox_telemetry_parse — 2026-12-12 10:18:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4538360 lines=10309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9976 |
| `store_fuse_start` | 315 |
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
| `chromeBrowserPssKb` | {'int': 9976} |
| `chromeGpuPssKb` | {'int': 9976} |
| `chromeOtherPssKb` | {'int': 9976} |
| `chromeProcesses` | {'int': 9976} |
| `chromeProfiles` | {'int': 9976} |
| `chromeRendererMaxPssKb` | {'int': 9976} |
| `chromeRendererPssKb` | {'int': 9976} |
| `chromeRenderers` | {'int': 9976} |
| `chromeTabs` | {'int': 9976} |
| `chromeTabsProbedProfiles` | {'int': 9976} |
| `chromeUtilityPssKb` | {'int': 9976} |
| `desktopPssKb` | {'int': 9976} |
| `hostPssKb` | {'int': 9976} |
| `kind` | {'str': 9976} |
| `memAvailableKb` | {'int': 9976} |
| `memTotalKb` | {'int': 9976} |
| `otherPssKb` | {'int': 9976} |
| `processes` | {'int': 9976} |
| `pssFallbackProcesses` | {'int': 9976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 315} |
| `kind` | {'str': 315} |
| `source` | {'str': 315} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
