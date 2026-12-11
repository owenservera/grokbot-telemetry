# sandbox_telemetry_parse — 2026-12-11 10:51:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4137018 lines=9231
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9126 |
| `store_fuse_start` | 87 |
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
| `chromeBrowserPssKb` | {'int': 9126} |
| `chromeGpuPssKb` | {'int': 9126} |
| `chromeOtherPssKb` | {'int': 9126} |
| `chromeProcesses` | {'int': 9126} |
| `chromeProfiles` | {'int': 9126} |
| `chromeRendererMaxPssKb` | {'int': 9126} |
| `chromeRendererPssKb` | {'int': 9126} |
| `chromeRenderers` | {'int': 9126} |
| `chromeTabs` | {'int': 9126} |
| `chromeTabsProbedProfiles` | {'int': 9126} |
| `chromeUtilityPssKb` | {'int': 9126} |
| `desktopPssKb` | {'int': 9126} |
| `hostPssKb` | {'int': 9126} |
| `kind` | {'str': 9126} |
| `memAvailableKb` | {'int': 9126} |
| `memTotalKb` | {'int': 9126} |
| `otherPssKb` | {'int': 9126} |
| `processes` | {'int': 9126} |
| `pssFallbackProcesses` | {'int': 9126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 87} |
| `kind` | {'str': 87} |
| `source` | {'str': 87} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
