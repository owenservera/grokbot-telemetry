# sandbox_telemetry_parse — 2026-12-11 22:18:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4342665 lines=9771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9564 |
| `store_fuse_start` | 189 |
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
| `chromeBrowserPssKb` | {'int': 9564} |
| `chromeGpuPssKb` | {'int': 9564} |
| `chromeOtherPssKb` | {'int': 9564} |
| `chromeProcesses` | {'int': 9564} |
| `chromeProfiles` | {'int': 9564} |
| `chromeRendererMaxPssKb` | {'int': 9564} |
| `chromeRendererPssKb` | {'int': 9564} |
| `chromeRenderers` | {'int': 9564} |
| `chromeTabs` | {'int': 9564} |
| `chromeTabsProbedProfiles` | {'int': 9564} |
| `chromeUtilityPssKb` | {'int': 9564} |
| `desktopPssKb` | {'int': 9564} |
| `hostPssKb` | {'int': 9564} |
| `kind` | {'str': 9564} |
| `memAvailableKb` | {'int': 9564} |
| `memTotalKb` | {'int': 9564} |
| `otherPssKb` | {'int': 9564} |
| `processes` | {'int': 9564} |
| `pssFallbackProcesses` | {'int': 9564} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 189} |
| `kind` | {'str': 189} |
| `source` | {'str': 189} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
