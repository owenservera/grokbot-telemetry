# sandbox_telemetry_parse — 2026-12-12 06:57:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4480515 lines=10151
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9854 |
| `store_fuse_start` | 279 |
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
| `chromeBrowserPssKb` | {'int': 9854} |
| `chromeGpuPssKb` | {'int': 9854} |
| `chromeOtherPssKb` | {'int': 9854} |
| `chromeProcesses` | {'int': 9854} |
| `chromeProfiles` | {'int': 9854} |
| `chromeRendererMaxPssKb` | {'int': 9854} |
| `chromeRendererPssKb` | {'int': 9854} |
| `chromeRenderers` | {'int': 9854} |
| `chromeTabs` | {'int': 9854} |
| `chromeTabsProbedProfiles` | {'int': 9854} |
| `chromeUtilityPssKb` | {'int': 9854} |
| `desktopPssKb` | {'int': 9854} |
| `hostPssKb` | {'int': 9854} |
| `kind` | {'str': 9854} |
| `memAvailableKb` | {'int': 9854} |
| `memTotalKb` | {'int': 9854} |
| `otherPssKb` | {'int': 9854} |
| `processes` | {'int': 9854} |
| `pssFallbackProcesses` | {'int': 9854} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 279} |
| `kind` | {'str': 279} |
| `source` | {'str': 279} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
