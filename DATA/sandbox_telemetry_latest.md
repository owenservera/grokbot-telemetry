# sandbox_telemetry_parse — 2026-12-11 20:31:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4312015 lines=9689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9499 |
| `store_fuse_start` | 172 |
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
| `chromeBrowserPssKb` | {'int': 9499} |
| `chromeGpuPssKb` | {'int': 9499} |
| `chromeOtherPssKb` | {'int': 9499} |
| `chromeProcesses` | {'int': 9499} |
| `chromeProfiles` | {'int': 9499} |
| `chromeRendererMaxPssKb` | {'int': 9499} |
| `chromeRendererPssKb` | {'int': 9499} |
| `chromeRenderers` | {'int': 9499} |
| `chromeTabs` | {'int': 9499} |
| `chromeTabsProbedProfiles` | {'int': 9499} |
| `chromeUtilityPssKb` | {'int': 9499} |
| `desktopPssKb` | {'int': 9499} |
| `hostPssKb` | {'int': 9499} |
| `kind` | {'str': 9499} |
| `memAvailableKb` | {'int': 9499} |
| `memTotalKb` | {'int': 9499} |
| `otherPssKb` | {'int': 9499} |
| `processes` | {'int': 9499} |
| `pssFallbackProcesses` | {'int': 9499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 172} |
| `kind` | {'str': 172} |
| `source` | {'str': 172} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
