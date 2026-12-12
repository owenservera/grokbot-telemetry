# sandbox_telemetry_parse — 2026-12-12 11:22:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4559530 lines=10365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10021 |
| `store_fuse_start` | 326 |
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
| `chromeBrowserPssKb` | {'int': 10021} |
| `chromeGpuPssKb` | {'int': 10021} |
| `chromeOtherPssKb` | {'int': 10021} |
| `chromeProcesses` | {'int': 10021} |
| `chromeProfiles` | {'int': 10021} |
| `chromeRendererMaxPssKb` | {'int': 10021} |
| `chromeRendererPssKb` | {'int': 10021} |
| `chromeRenderers` | {'int': 10021} |
| `chromeTabs` | {'int': 10021} |
| `chromeTabsProbedProfiles` | {'int': 10021} |
| `chromeUtilityPssKb` | {'int': 10021} |
| `desktopPssKb` | {'int': 10021} |
| `hostPssKb` | {'int': 10021} |
| `kind` | {'str': 10021} |
| `memAvailableKb` | {'int': 10021} |
| `memTotalKb` | {'int': 10021} |
| `otherPssKb` | {'int': 10021} |
| `processes` | {'int': 10021} |
| `pssFallbackProcesses` | {'int': 10021} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 326} |
| `kind` | {'str': 326} |
| `source` | {'str': 326} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
