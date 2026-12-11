# sandbox_telemetry_parse — 2026-12-11 21:55:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4337846 lines=9757
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9554 |
| `store_fuse_start` | 185 |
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
| `chromeBrowserPssKb` | {'int': 9554} |
| `chromeGpuPssKb` | {'int': 9554} |
| `chromeOtherPssKb` | {'int': 9554} |
| `chromeProcesses` | {'int': 9554} |
| `chromeProfiles` | {'int': 9554} |
| `chromeRendererMaxPssKb` | {'int': 9554} |
| `chromeRendererPssKb` | {'int': 9554} |
| `chromeRenderers` | {'int': 9554} |
| `chromeTabs` | {'int': 9554} |
| `chromeTabsProbedProfiles` | {'int': 9554} |
| `chromeUtilityPssKb` | {'int': 9554} |
| `desktopPssKb` | {'int': 9554} |
| `hostPssKb` | {'int': 9554} |
| `kind` | {'str': 9554} |
| `memAvailableKb` | {'int': 9554} |
| `memTotalKb` | {'int': 9554} |
| `otherPssKb` | {'int': 9554} |
| `processes` | {'int': 9554} |
| `pssFallbackProcesses` | {'int': 9554} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 185} |
| `kind` | {'str': 185} |
| `source` | {'str': 185} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
