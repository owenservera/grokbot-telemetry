# sandbox_telemetry_parse — 2026-12-11 03:08:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4001247 lines=8869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8838 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 13 |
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
| `chromeBrowserPssKb` | {'int': 8838} |
| `chromeGpuPssKb` | {'int': 8838} |
| `chromeOtherPssKb` | {'int': 8838} |
| `chromeProcesses` | {'int': 8838} |
| `chromeProfiles` | {'int': 8838} |
| `chromeRendererMaxPssKb` | {'int': 8838} |
| `chromeRendererPssKb` | {'int': 8838} |
| `chromeRenderers` | {'int': 8838} |
| `chromeTabs` | {'int': 8838} |
| `chromeTabsProbedProfiles` | {'int': 8838} |
| `chromeUtilityPssKb` | {'int': 8838} |
| `desktopPssKb` | {'int': 8838} |
| `hostPssKb` | {'int': 8838} |
| `kind` | {'str': 8838} |
| `memAvailableKb` | {'int': 8838} |
| `memTotalKb` | {'int': 8838} |
| `otherPssKb` | {'int': 8838} |
| `processes` | {'int': 8838} |
| `pssFallbackProcesses` | {'int': 8838} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 13} |
| `kind` | {'str': 13} |
| `source` | {'str': 13} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
