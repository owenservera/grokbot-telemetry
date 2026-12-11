# sandbox_telemetry_parse — 2026-12-11 20:04:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4304481 lines=9669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9483 |
| `store_fuse_start` | 168 |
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
| `chromeBrowserPssKb` | {'int': 9483} |
| `chromeGpuPssKb` | {'int': 9483} |
| `chromeOtherPssKb` | {'int': 9483} |
| `chromeProcesses` | {'int': 9483} |
| `chromeProfiles` | {'int': 9483} |
| `chromeRendererMaxPssKb` | {'int': 9483} |
| `chromeRendererPssKb` | {'int': 9483} |
| `chromeRenderers` | {'int': 9483} |
| `chromeTabs` | {'int': 9483} |
| `chromeTabsProbedProfiles` | {'int': 9483} |
| `chromeUtilityPssKb` | {'int': 9483} |
| `desktopPssKb` | {'int': 9483} |
| `hostPssKb` | {'int': 9483} |
| `kind` | {'str': 9483} |
| `memAvailableKb` | {'int': 9483} |
| `memTotalKb` | {'int': 9483} |
| `otherPssKb` | {'int': 9483} |
| `processes` | {'int': 9483} |
| `pssFallbackProcesses` | {'int': 9483} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 168} |
| `kind` | {'str': 168} |
| `source` | {'str': 168} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
