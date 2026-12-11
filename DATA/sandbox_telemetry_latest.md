# sandbox_telemetry_parse — 2026-12-11 02:56:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3996641 lines=8858
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8828 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 12 |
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
| `chromeBrowserPssKb` | {'int': 8828} |
| `chromeGpuPssKb` | {'int': 8828} |
| `chromeOtherPssKb` | {'int': 8828} |
| `chromeProcesses` | {'int': 8828} |
| `chromeProfiles` | {'int': 8828} |
| `chromeRendererMaxPssKb` | {'int': 8828} |
| `chromeRendererPssKb` | {'int': 8828} |
| `chromeRenderers` | {'int': 8828} |
| `chromeTabs` | {'int': 8828} |
| `chromeTabsProbedProfiles` | {'int': 8828} |
| `chromeUtilityPssKb` | {'int': 8828} |
| `desktopPssKb` | {'int': 8828} |
| `hostPssKb` | {'int': 8828} |
| `kind` | {'str': 8828} |
| `memAvailableKb` | {'int': 8828} |
| `memTotalKb` | {'int': 8828} |
| `otherPssKb` | {'int': 8828} |
| `processes` | {'int': 8828} |
| `pssFallbackProcesses` | {'int': 8828} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 12} |
| `kind` | {'str': 12} |
| `source` | {'str': 12} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
