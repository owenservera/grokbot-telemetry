# sandbox_telemetry_parse — 2026-12-12 11:11:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4554860 lines=10353
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10011 |
| `store_fuse_start` | 324 |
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
| `chromeBrowserPssKb` | {'int': 10011} |
| `chromeGpuPssKb` | {'int': 10011} |
| `chromeOtherPssKb` | {'int': 10011} |
| `chromeProcesses` | {'int': 10011} |
| `chromeProfiles` | {'int': 10011} |
| `chromeRendererMaxPssKb` | {'int': 10011} |
| `chromeRendererPssKb` | {'int': 10011} |
| `chromeRenderers` | {'int': 10011} |
| `chromeTabs` | {'int': 10011} |
| `chromeTabsProbedProfiles` | {'int': 10011} |
| `chromeUtilityPssKb` | {'int': 10011} |
| `desktopPssKb` | {'int': 10011} |
| `hostPssKb` | {'int': 10011} |
| `kind` | {'str': 10011} |
| `memAvailableKb` | {'int': 10011} |
| `memTotalKb` | {'int': 10011} |
| `otherPssKb` | {'int': 10011} |
| `processes` | {'int': 10011} |
| `pssFallbackProcesses` | {'int': 10011} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 324} |
| `kind` | {'str': 324} |
| `source` | {'str': 324} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
