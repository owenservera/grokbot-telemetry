# sandbox_telemetry_parse — 2026-12-11 06:33:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4062209 lines=9033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8967 |
| `store_fuse_start` | 48 |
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
| `chromeBrowserPssKb` | {'int': 8967} |
| `chromeGpuPssKb` | {'int': 8967} |
| `chromeOtherPssKb` | {'int': 8967} |
| `chromeProcesses` | {'int': 8967} |
| `chromeProfiles` | {'int': 8967} |
| `chromeRendererMaxPssKb` | {'int': 8967} |
| `chromeRendererPssKb` | {'int': 8967} |
| `chromeRenderers` | {'int': 8967} |
| `chromeTabs` | {'int': 8967} |
| `chromeTabsProbedProfiles` | {'int': 8967} |
| `chromeUtilityPssKb` | {'int': 8967} |
| `desktopPssKb` | {'int': 8967} |
| `hostPssKb` | {'int': 8967} |
| `kind` | {'str': 8967} |
| `memAvailableKb` | {'int': 8967} |
| `memTotalKb` | {'int': 8967} |
| `otherPssKb` | {'int': 8967} |
| `processes` | {'int': 8967} |
| `pssFallbackProcesses` | {'int': 8967} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 48} |
| `kind` | {'str': 48} |
| `source` | {'str': 48} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
