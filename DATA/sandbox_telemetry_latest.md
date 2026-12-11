# sandbox_telemetry_parse — 2026-12-11 06:12:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4053550 lines=9013
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8948 |
| `store_fuse_start` | 47 |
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
| `chromeBrowserPssKb` | {'int': 8948} |
| `chromeGpuPssKb` | {'int': 8948} |
| `chromeOtherPssKb` | {'int': 8948} |
| `chromeProcesses` | {'int': 8948} |
| `chromeProfiles` | {'int': 8948} |
| `chromeRendererMaxPssKb` | {'int': 8948} |
| `chromeRendererPssKb` | {'int': 8948} |
| `chromeRenderers` | {'int': 8948} |
| `chromeTabs` | {'int': 8948} |
| `chromeTabsProbedProfiles` | {'int': 8948} |
| `chromeUtilityPssKb` | {'int': 8948} |
| `desktopPssKb` | {'int': 8948} |
| `hostPssKb` | {'int': 8948} |
| `kind` | {'str': 8948} |
| `memAvailableKb` | {'int': 8948} |
| `memTotalKb` | {'int': 8948} |
| `otherPssKb` | {'int': 8948} |
| `processes` | {'int': 8948} |
| `pssFallbackProcesses` | {'int': 8948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 47} |
| `kind` | {'str': 47} |
| `source` | {'str': 47} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
