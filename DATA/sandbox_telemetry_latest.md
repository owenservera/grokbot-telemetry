# sandbox_telemetry_parse — 2026-12-12 06:11:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4467033 lines=10117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9825 |
| `store_fuse_start` | 274 |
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
| `chromeBrowserPssKb` | {'int': 9825} |
| `chromeGpuPssKb` | {'int': 9825} |
| `chromeOtherPssKb` | {'int': 9825} |
| `chromeProcesses` | {'int': 9825} |
| `chromeProfiles` | {'int': 9825} |
| `chromeRendererMaxPssKb` | {'int': 9825} |
| `chromeRendererPssKb` | {'int': 9825} |
| `chromeRenderers` | {'int': 9825} |
| `chromeTabs` | {'int': 9825} |
| `chromeTabsProbedProfiles` | {'int': 9825} |
| `chromeUtilityPssKb` | {'int': 9825} |
| `desktopPssKb` | {'int': 9825} |
| `hostPssKb` | {'int': 9825} |
| `kind` | {'str': 9825} |
| `memAvailableKb` | {'int': 9825} |
| `memTotalKb` | {'int': 9825} |
| `otherPssKb` | {'int': 9825} |
| `processes` | {'int': 9825} |
| `pssFallbackProcesses` | {'int': 9825} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 274} |
| `kind` | {'str': 274} |
| `source` | {'str': 274} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
