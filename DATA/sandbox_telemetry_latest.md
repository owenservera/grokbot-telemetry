# sandbox_telemetry_parse — 2026-12-12 07:38:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4492789 lines=10184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9880 |
| `store_fuse_start` | 286 |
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
| `chromeBrowserPssKb` | {'int': 9880} |
| `chromeGpuPssKb` | {'int': 9880} |
| `chromeOtherPssKb` | {'int': 9880} |
| `chromeProcesses` | {'int': 9880} |
| `chromeProfiles` | {'int': 9880} |
| `chromeRendererMaxPssKb` | {'int': 9880} |
| `chromeRendererPssKb` | {'int': 9880} |
| `chromeRenderers` | {'int': 9880} |
| `chromeTabs` | {'int': 9880} |
| `chromeTabsProbedProfiles` | {'int': 9880} |
| `chromeUtilityPssKb` | {'int': 9880} |
| `desktopPssKb` | {'int': 9880} |
| `hostPssKb` | {'int': 9880} |
| `kind` | {'str': 9880} |
| `memAvailableKb` | {'int': 9880} |
| `memTotalKb` | {'int': 9880} |
| `otherPssKb` | {'int': 9880} |
| `processes` | {'int': 9880} |
| `pssFallbackProcesses` | {'int': 9880} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 286} |
| `kind` | {'str': 286} |
| `source` | {'str': 286} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
