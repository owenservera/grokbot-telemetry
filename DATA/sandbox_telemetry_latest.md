# sandbox_telemetry_parse — 2026-12-11 06:23:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4057689 lines=9023
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8957 |
| `store_fuse_start` | 48 |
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
| `chromeBrowserPssKb` | {'int': 8957} |
| `chromeGpuPssKb` | {'int': 8957} |
| `chromeOtherPssKb` | {'int': 8957} |
| `chromeProcesses` | {'int': 8957} |
| `chromeProfiles` | {'int': 8957} |
| `chromeRendererMaxPssKb` | {'int': 8957} |
| `chromeRendererPssKb` | {'int': 8957} |
| `chromeRenderers` | {'int': 8957} |
| `chromeTabs` | {'int': 8957} |
| `chromeTabsProbedProfiles` | {'int': 8957} |
| `chromeUtilityPssKb` | {'int': 8957} |
| `desktopPssKb` | {'int': 8957} |
| `hostPssKb` | {'int': 8957} |
| `kind` | {'str': 8957} |
| `memAvailableKb` | {'int': 8957} |
| `memTotalKb` | {'int': 8957} |
| `otherPssKb` | {'int': 8957} |
| `processes` | {'int': 8957} |
| `pssFallbackProcesses` | {'int': 8957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 48} |
| `kind` | {'str': 48} |
| `source` | {'str': 48} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
