# sandbox_telemetry_parse — 2026-12-12 12:15:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4576403 lines=10409
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10057 |
| `store_fuse_start` | 334 |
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
| `chromeBrowserPssKb` | {'int': 10057} |
| `chromeGpuPssKb` | {'int': 10057} |
| `chromeOtherPssKb` | {'int': 10057} |
| `chromeProcesses` | {'int': 10057} |
| `chromeProfiles` | {'int': 10057} |
| `chromeRendererMaxPssKb` | {'int': 10057} |
| `chromeRendererPssKb` | {'int': 10057} |
| `chromeRenderers` | {'int': 10057} |
| `chromeTabs` | {'int': 10057} |
| `chromeTabsProbedProfiles` | {'int': 10057} |
| `chromeUtilityPssKb` | {'int': 10057} |
| `desktopPssKb` | {'int': 10057} |
| `hostPssKb` | {'int': 10057} |
| `kind` | {'str': 10057} |
| `memAvailableKb` | {'int': 10057} |
| `memTotalKb` | {'int': 10057} |
| `otherPssKb` | {'int': 10057} |
| `processes` | {'int': 10057} |
| `pssFallbackProcesses` | {'int': 10057} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 334} |
| `kind` | {'str': 334} |
| `source` | {'str': 334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
