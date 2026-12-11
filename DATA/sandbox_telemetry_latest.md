# sandbox_telemetry_parse — 2026-12-11 20:18:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4306891 lines=9676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9488 |
| `store_fuse_start` | 170 |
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
| `chromeBrowserPssKb` | {'int': 9488} |
| `chromeGpuPssKb` | {'int': 9488} |
| `chromeOtherPssKb` | {'int': 9488} |
| `chromeProcesses` | {'int': 9488} |
| `chromeProfiles` | {'int': 9488} |
| `chromeRendererMaxPssKb` | {'int': 9488} |
| `chromeRendererPssKb` | {'int': 9488} |
| `chromeRenderers` | {'int': 9488} |
| `chromeTabs` | {'int': 9488} |
| `chromeTabsProbedProfiles` | {'int': 9488} |
| `chromeUtilityPssKb` | {'int': 9488} |
| `desktopPssKb` | {'int': 9488} |
| `hostPssKb` | {'int': 9488} |
| `kind` | {'str': 9488} |
| `memAvailableKb` | {'int': 9488} |
| `memTotalKb` | {'int': 9488} |
| `otherPssKb` | {'int': 9488} |
| `processes` | {'int': 9488} |
| `pssFallbackProcesses` | {'int': 9488} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 170} |
| `kind` | {'str': 170} |
| `source` | {'str': 170} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
