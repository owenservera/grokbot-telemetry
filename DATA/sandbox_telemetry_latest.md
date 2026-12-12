# sandbox_telemetry_parse — 2026-12-12 15:33:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4633205 lines=10563
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10177 |
| `store_fuse_start` | 368 |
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
| `chromeBrowserPssKb` | {'int': 10177} |
| `chromeGpuPssKb` | {'int': 10177} |
| `chromeOtherPssKb` | {'int': 10177} |
| `chromeProcesses` | {'int': 10177} |
| `chromeProfiles` | {'int': 10177} |
| `chromeRendererMaxPssKb` | {'int': 10177} |
| `chromeRendererPssKb` | {'int': 10177} |
| `chromeRenderers` | {'int': 10177} |
| `chromeTabs` | {'int': 10177} |
| `chromeTabsProbedProfiles` | {'int': 10177} |
| `chromeUtilityPssKb` | {'int': 10177} |
| `desktopPssKb` | {'int': 10177} |
| `hostPssKb` | {'int': 10177} |
| `kind` | {'str': 10177} |
| `memAvailableKb` | {'int': 10177} |
| `memTotalKb` | {'int': 10177} |
| `otherPssKb` | {'int': 10177} |
| `processes` | {'int': 10177} |
| `pssFallbackProcesses` | {'int': 10177} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 368} |
| `kind` | {'str': 368} |
| `source` | {'str': 368} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
