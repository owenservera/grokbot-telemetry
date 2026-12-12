# sandbox_telemetry_parse — 2026-12-12 04:31:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4439383 lines=10040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9767 |
| `store_fuse_start` | 255 |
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
| `chromeBrowserPssKb` | {'int': 9767} |
| `chromeGpuPssKb` | {'int': 9767} |
| `chromeOtherPssKb` | {'int': 9767} |
| `chromeProcesses` | {'int': 9767} |
| `chromeProfiles` | {'int': 9767} |
| `chromeRendererMaxPssKb` | {'int': 9767} |
| `chromeRendererPssKb` | {'int': 9767} |
| `chromeRenderers` | {'int': 9767} |
| `chromeTabs` | {'int': 9767} |
| `chromeTabsProbedProfiles` | {'int': 9767} |
| `chromeUtilityPssKb` | {'int': 9767} |
| `desktopPssKb` | {'int': 9767} |
| `hostPssKb` | {'int': 9767} |
| `kind` | {'str': 9767} |
| `memAvailableKb` | {'int': 9767} |
| `memTotalKb` | {'int': 9767} |
| `otherPssKb` | {'int': 9767} |
| `processes` | {'int': 9767} |
| `pssFallbackProcesses` | {'int': 9767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 255} |
| `kind` | {'str': 255} |
| `source` | {'str': 255} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
