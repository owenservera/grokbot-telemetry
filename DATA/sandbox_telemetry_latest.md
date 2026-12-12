# sandbox_telemetry_parse — 2026-12-12 10:28:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4542954 lines=10320
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9986 |
| `store_fuse_start` | 316 |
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
| `chromeBrowserPssKb` | {'int': 9986} |
| `chromeGpuPssKb` | {'int': 9986} |
| `chromeOtherPssKb` | {'int': 9986} |
| `chromeProcesses` | {'int': 9986} |
| `chromeProfiles` | {'int': 9986} |
| `chromeRendererMaxPssKb` | {'int': 9986} |
| `chromeRendererPssKb` | {'int': 9986} |
| `chromeRenderers` | {'int': 9986} |
| `chromeTabs` | {'int': 9986} |
| `chromeTabsProbedProfiles` | {'int': 9986} |
| `chromeUtilityPssKb` | {'int': 9986} |
| `desktopPssKb` | {'int': 9986} |
| `hostPssKb` | {'int': 9986} |
| `kind` | {'str': 9986} |
| `memAvailableKb` | {'int': 9986} |
| `memTotalKb` | {'int': 9986} |
| `otherPssKb` | {'int': 9986} |
| `processes` | {'int': 9986} |
| `pssFallbackProcesses` | {'int': 9986} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 316} |
| `kind` | {'str': 316} |
| `source` | {'str': 316} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
