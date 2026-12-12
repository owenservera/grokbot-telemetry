# sandbox_telemetry_parse — 2026-12-12 13:09:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4591175 lines=10450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10088 |
| `store_fuse_start` | 344 |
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
| `chromeBrowserPssKb` | {'int': 10088} |
| `chromeGpuPssKb` | {'int': 10088} |
| `chromeOtherPssKb` | {'int': 10088} |
| `chromeProcesses` | {'int': 10088} |
| `chromeProfiles` | {'int': 10088} |
| `chromeRendererMaxPssKb` | {'int': 10088} |
| `chromeRendererPssKb` | {'int': 10088} |
| `chromeRenderers` | {'int': 10088} |
| `chromeTabs` | {'int': 10088} |
| `chromeTabsProbedProfiles` | {'int': 10088} |
| `chromeUtilityPssKb` | {'int': 10088} |
| `desktopPssKb` | {'int': 10088} |
| `hostPssKb` | {'int': 10088} |
| `kind` | {'str': 10088} |
| `memAvailableKb` | {'int': 10088} |
| `memTotalKb` | {'int': 10088} |
| `otherPssKb` | {'int': 10088} |
| `processes` | {'int': 10088} |
| `pssFallbackProcesses` | {'int': 10088} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 344} |
| `kind` | {'str': 344} |
| `source` | {'str': 344} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
