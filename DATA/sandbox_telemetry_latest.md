# sandbox_telemetry_parse — 2026-12-11 01:58:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3980030 lines=8813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8793 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `store_fuse_start` | 2 |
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
| `chromeBrowserPssKb` | {'int': 8793} |
| `chromeGpuPssKb` | {'int': 8793} |
| `chromeOtherPssKb` | {'int': 8793} |
| `chromeProcesses` | {'int': 8793} |
| `chromeProfiles` | {'int': 8793} |
| `chromeRendererMaxPssKb` | {'int': 8793} |
| `chromeRendererPssKb` | {'int': 8793} |
| `chromeRenderers` | {'int': 8793} |
| `chromeTabs` | {'int': 8793} |
| `chromeTabsProbedProfiles` | {'int': 8793} |
| `chromeUtilityPssKb` | {'int': 8793} |
| `desktopPssKb` | {'int': 8793} |
| `hostPssKb` | {'int': 8793} |
| `kind` | {'str': 8793} |
| `memAvailableKb` | {'int': 8793} |
| `memTotalKb` | {'int': 8793} |
| `otherPssKb` | {'int': 8793} |
| `processes` | {'int': 8793} |
| `pssFallbackProcesses` | {'int': 8793} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 2} |
| `kind` | {'str': 2} |
| `source` | {'str': 2} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
