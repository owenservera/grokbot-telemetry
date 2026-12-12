# sandbox_telemetry_parse — 2026-12-12 14:58:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4623188 lines=10535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10156 |
| `store_fuse_start` | 361 |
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
| `chromeBrowserPssKb` | {'int': 10156} |
| `chromeGpuPssKb` | {'int': 10156} |
| `chromeOtherPssKb` | {'int': 10156} |
| `chromeProcesses` | {'int': 10156} |
| `chromeProfiles` | {'int': 10156} |
| `chromeRendererMaxPssKb` | {'int': 10156} |
| `chromeRendererPssKb` | {'int': 10156} |
| `chromeRenderers` | {'int': 10156} |
| `chromeTabs` | {'int': 10156} |
| `chromeTabsProbedProfiles` | {'int': 10156} |
| `chromeUtilityPssKb` | {'int': 10156} |
| `desktopPssKb` | {'int': 10156} |
| `hostPssKb` | {'int': 10156} |
| `kind` | {'str': 10156} |
| `memAvailableKb` | {'int': 10156} |
| `memTotalKb` | {'int': 10156} |
| `otherPssKb` | {'int': 10156} |
| `processes` | {'int': 10156} |
| `pssFallbackProcesses` | {'int': 10156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 361} |
| `kind` | {'str': 361} |
| `source` | {'str': 361} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
