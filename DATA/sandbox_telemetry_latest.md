# sandbox_telemetry_parse — 2026-12-11 04:48:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4029744 lines=8947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8898 |
| `store_fuse_start` | 31 |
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
| `chromeBrowserPssKb` | {'int': 8898} |
| `chromeGpuPssKb` | {'int': 8898} |
| `chromeOtherPssKb` | {'int': 8898} |
| `chromeProcesses` | {'int': 8898} |
| `chromeProfiles` | {'int': 8898} |
| `chromeRendererMaxPssKb` | {'int': 8898} |
| `chromeRendererPssKb` | {'int': 8898} |
| `chromeRenderers` | {'int': 8898} |
| `chromeTabs` | {'int': 8898} |
| `chromeTabsProbedProfiles` | {'int': 8898} |
| `chromeUtilityPssKb` | {'int': 8898} |
| `desktopPssKb` | {'int': 8898} |
| `hostPssKb` | {'int': 8898} |
| `kind` | {'str': 8898} |
| `memAvailableKb` | {'int': 8898} |
| `memTotalKb` | {'int': 8898} |
| `otherPssKb` | {'int': 8898} |
| `processes` | {'int': 8898} |
| `pssFallbackProcesses` | {'int': 8898} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 31} |
| `kind` | {'str': 31} |
| `source` | {'str': 31} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
