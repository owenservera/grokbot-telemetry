# sandbox_telemetry_parse — 2026-12-11 06:28:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4059949 lines=9028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8962 |
| `store_fuse_start` | 48 |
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
| `chromeBrowserPssKb` | {'int': 8962} |
| `chromeGpuPssKb` | {'int': 8962} |
| `chromeOtherPssKb` | {'int': 8962} |
| `chromeProcesses` | {'int': 8962} |
| `chromeProfiles` | {'int': 8962} |
| `chromeRendererMaxPssKb` | {'int': 8962} |
| `chromeRendererPssKb` | {'int': 8962} |
| `chromeRenderers` | {'int': 8962} |
| `chromeTabs` | {'int': 8962} |
| `chromeTabsProbedProfiles` | {'int': 8962} |
| `chromeUtilityPssKb` | {'int': 8962} |
| `desktopPssKb` | {'int': 8962} |
| `hostPssKb` | {'int': 8962} |
| `kind` | {'str': 8962} |
| `memAvailableKb` | {'int': 8962} |
| `memTotalKb` | {'int': 8962} |
| `otherPssKb` | {'int': 8962} |
| `processes` | {'int': 8962} |
| `pssFallbackProcesses` | {'int': 8962} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 48} |
| `kind` | {'str': 48} |
| `source` | {'str': 48} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
