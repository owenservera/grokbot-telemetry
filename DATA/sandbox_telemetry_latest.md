# sandbox_telemetry_parse — 2026-12-12 10:46:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4547776 lines=10334
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9996 |
| `store_fuse_start` | 320 |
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
| `chromeBrowserPssKb` | {'int': 9996} |
| `chromeGpuPssKb` | {'int': 9996} |
| `chromeOtherPssKb` | {'int': 9996} |
| `chromeProcesses` | {'int': 9996} |
| `chromeProfiles` | {'int': 9996} |
| `chromeRendererMaxPssKb` | {'int': 9996} |
| `chromeRendererPssKb` | {'int': 9996} |
| `chromeRenderers` | {'int': 9996} |
| `chromeTabs` | {'int': 9996} |
| `chromeTabsProbedProfiles` | {'int': 9996} |
| `chromeUtilityPssKb` | {'int': 9996} |
| `desktopPssKb` | {'int': 9996} |
| `hostPssKb` | {'int': 9996} |
| `kind` | {'str': 9996} |
| `memAvailableKb` | {'int': 9996} |
| `memTotalKb` | {'int': 9996} |
| `otherPssKb` | {'int': 9996} |
| `processes` | {'int': 9996} |
| `pssFallbackProcesses` | {'int': 9996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 320} |
| `kind` | {'str': 320} |
| `source` | {'str': 320} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
