# sandbox_telemetry_parse — 2026-12-11 14:27:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4201726 lines=9400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9264 |
| `store_fuse_start` | 118 |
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
| `chromeBrowserPssKb` | {'int': 9264} |
| `chromeGpuPssKb` | {'int': 9264} |
| `chromeOtherPssKb` | {'int': 9264} |
| `chromeProcesses` | {'int': 9264} |
| `chromeProfiles` | {'int': 9264} |
| `chromeRendererMaxPssKb` | {'int': 9264} |
| `chromeRendererPssKb` | {'int': 9264} |
| `chromeRenderers` | {'int': 9264} |
| `chromeTabs` | {'int': 9264} |
| `chromeTabsProbedProfiles` | {'int': 9264} |
| `chromeUtilityPssKb` | {'int': 9264} |
| `desktopPssKb` | {'int': 9264} |
| `hostPssKb` | {'int': 9264} |
| `kind` | {'str': 9264} |
| `memAvailableKb` | {'int': 9264} |
| `memTotalKb` | {'int': 9264} |
| `otherPssKb` | {'int': 9264} |
| `processes` | {'int': 9264} |
| `pssFallbackProcesses` | {'int': 9264} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 118} |
| `kind` | {'str': 118} |
| `source` | {'str': 118} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
