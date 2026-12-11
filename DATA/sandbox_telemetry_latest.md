# sandbox_telemetry_parse — 2026-12-11 06:03:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4051140 lines=9006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8943 |
| `store_fuse_start` | 45 |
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
| `chromeBrowserPssKb` | {'int': 8943} |
| `chromeGpuPssKb` | {'int': 8943} |
| `chromeOtherPssKb` | {'int': 8943} |
| `chromeProcesses` | {'int': 8943} |
| `chromeProfiles` | {'int': 8943} |
| `chromeRendererMaxPssKb` | {'int': 8943} |
| `chromeRendererPssKb` | {'int': 8943} |
| `chromeRenderers` | {'int': 8943} |
| `chromeTabs` | {'int': 8943} |
| `chromeTabsProbedProfiles` | {'int': 8943} |
| `chromeUtilityPssKb` | {'int': 8943} |
| `desktopPssKb` | {'int': 8943} |
| `hostPssKb` | {'int': 8943} |
| `kind` | {'str': 8943} |
| `memAvailableKb` | {'int': 8943} |
| `memTotalKb` | {'int': 8943} |
| `otherPssKb` | {'int': 8943} |
| `processes` | {'int': 8943} |
| `pssFallbackProcesses` | {'int': 8943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 45} |
| `kind` | {'str': 45} |
| `source` | {'str': 45} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
