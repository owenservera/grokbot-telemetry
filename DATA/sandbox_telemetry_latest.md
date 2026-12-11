# sandbox_telemetry_parse — 2026-12-11 14:16:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4197130 lines=9389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9254 |
| `store_fuse_start` | 117 |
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
| `chromeBrowserPssKb` | {'int': 9254} |
| `chromeGpuPssKb` | {'int': 9254} |
| `chromeOtherPssKb` | {'int': 9254} |
| `chromeProcesses` | {'int': 9254} |
| `chromeProfiles` | {'int': 9254} |
| `chromeRendererMaxPssKb` | {'int': 9254} |
| `chromeRendererPssKb` | {'int': 9254} |
| `chromeRenderers` | {'int': 9254} |
| `chromeTabs` | {'int': 9254} |
| `chromeTabsProbedProfiles` | {'int': 9254} |
| `chromeUtilityPssKb` | {'int': 9254} |
| `desktopPssKb` | {'int': 9254} |
| `hostPssKb` | {'int': 9254} |
| `kind` | {'str': 9254} |
| `memAvailableKb` | {'int': 9254} |
| `memTotalKb` | {'int': 9254} |
| `otherPssKb` | {'int': 9254} |
| `processes` | {'int': 9254} |
| `pssFallbackProcesses` | {'int': 9254} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 117} |
| `kind` | {'str': 117} |
| `source` | {'str': 117} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
