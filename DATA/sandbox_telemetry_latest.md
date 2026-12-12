# sandbox_telemetry_parse — 2026-12-12 14:28:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4613318 lines=10509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10135 |
| `store_fuse_start` | 356 |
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
| `chromeBrowserPssKb` | {'int': 10135} |
| `chromeGpuPssKb` | {'int': 10135} |
| `chromeOtherPssKb` | {'int': 10135} |
| `chromeProcesses` | {'int': 10135} |
| `chromeProfiles` | {'int': 10135} |
| `chromeRendererMaxPssKb` | {'int': 10135} |
| `chromeRendererPssKb` | {'int': 10135} |
| `chromeRenderers` | {'int': 10135} |
| `chromeTabs` | {'int': 10135} |
| `chromeTabsProbedProfiles` | {'int': 10135} |
| `chromeUtilityPssKb` | {'int': 10135} |
| `desktopPssKb` | {'int': 10135} |
| `hostPssKb` | {'int': 10135} |
| `kind` | {'str': 10135} |
| `memAvailableKb` | {'int': 10135} |
| `memTotalKb` | {'int': 10135} |
| `otherPssKb` | {'int': 10135} |
| `processes` | {'int': 10135} |
| `pssFallbackProcesses` | {'int': 10135} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 356} |
| `kind` | {'str': 356} |
| `source` | {'str': 356} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
