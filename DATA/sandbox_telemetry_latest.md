# sandbox_telemetry_parse — 2026-12-12 11:47:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4566686 lines=10385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10036 |
| `store_fuse_start` | 331 |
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
| `chromeBrowserPssKb` | {'int': 10036} |
| `chromeGpuPssKb` | {'int': 10036} |
| `chromeOtherPssKb` | {'int': 10036} |
| `chromeProcesses` | {'int': 10036} |
| `chromeProfiles` | {'int': 10036} |
| `chromeRendererMaxPssKb` | {'int': 10036} |
| `chromeRendererPssKb` | {'int': 10036} |
| `chromeRenderers` | {'int': 10036} |
| `chromeTabs` | {'int': 10036} |
| `chromeTabsProbedProfiles` | {'int': 10036} |
| `chromeUtilityPssKb` | {'int': 10036} |
| `desktopPssKb` | {'int': 10036} |
| `hostPssKb` | {'int': 10036} |
| `kind` | {'str': 10036} |
| `memAvailableKb` | {'int': 10036} |
| `memTotalKb` | {'int': 10036} |
| `otherPssKb` | {'int': 10036} |
| `processes` | {'int': 10036} |
| `pssFallbackProcesses` | {'int': 10036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 331} |
| `kind` | {'str': 331} |
| `source` | {'str': 331} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
