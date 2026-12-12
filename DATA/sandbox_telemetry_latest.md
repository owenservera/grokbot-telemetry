# sandbox_telemetry_parse — 2026-12-12 14:33:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4616106 lines=10516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10141 |
| `store_fuse_start` | 357 |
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
| `chromeBrowserPssKb` | {'int': 10141} |
| `chromeGpuPssKb` | {'int': 10141} |
| `chromeOtherPssKb` | {'int': 10141} |
| `chromeProcesses` | {'int': 10141} |
| `chromeProfiles` | {'int': 10141} |
| `chromeRendererMaxPssKb` | {'int': 10141} |
| `chromeRendererPssKb` | {'int': 10141} |
| `chromeRenderers` | {'int': 10141} |
| `chromeTabs` | {'int': 10141} |
| `chromeTabsProbedProfiles` | {'int': 10141} |
| `chromeUtilityPssKb` | {'int': 10141} |
| `desktopPssKb` | {'int': 10141} |
| `hostPssKb` | {'int': 10141} |
| `kind` | {'str': 10141} |
| `memAvailableKb` | {'int': 10141} |
| `memTotalKb` | {'int': 10141} |
| `otherPssKb` | {'int': 10141} |
| `processes` | {'int': 10141} |
| `pssFallbackProcesses` | {'int': 10141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 357} |
| `kind` | {'str': 357} |
| `source` | {'str': 357} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
