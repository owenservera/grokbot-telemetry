# sandbox_telemetry_parse — 2026-12-12 15:44:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4636065 lines=10571
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10183 |
| `store_fuse_start` | 370 |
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
| `chromeBrowserPssKb` | {'int': 10183} |
| `chromeGpuPssKb` | {'int': 10183} |
| `chromeOtherPssKb` | {'int': 10183} |
| `chromeProcesses` | {'int': 10183} |
| `chromeProfiles` | {'int': 10183} |
| `chromeRendererMaxPssKb` | {'int': 10183} |
| `chromeRendererPssKb` | {'int': 10183} |
| `chromeRenderers` | {'int': 10183} |
| `chromeTabs` | {'int': 10183} |
| `chromeTabsProbedProfiles` | {'int': 10183} |
| `chromeUtilityPssKb` | {'int': 10183} |
| `desktopPssKb` | {'int': 10183} |
| `hostPssKb` | {'int': 10183} |
| `kind` | {'str': 10183} |
| `memAvailableKb` | {'int': 10183} |
| `memTotalKb` | {'int': 10183} |
| `otherPssKb` | {'int': 10183} |
| `processes` | {'int': 10183} |
| `pssFallbackProcesses` | {'int': 10183} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 370} |
| `kind` | {'str': 370} |
| `source` | {'str': 370} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
