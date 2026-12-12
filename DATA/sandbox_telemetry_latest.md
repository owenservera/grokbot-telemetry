# sandbox_telemetry_parse — 2026-12-12 01:34:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4395768 lines=9916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9676 |
| `store_fuse_start` | 222 |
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
| `chromeBrowserPssKb` | {'int': 9676} |
| `chromeGpuPssKb` | {'int': 9676} |
| `chromeOtherPssKb` | {'int': 9676} |
| `chromeProcesses` | {'int': 9676} |
| `chromeProfiles` | {'int': 9676} |
| `chromeRendererMaxPssKb` | {'int': 9676} |
| `chromeRendererPssKb` | {'int': 9676} |
| `chromeRenderers` | {'int': 9676} |
| `chromeTabs` | {'int': 9676} |
| `chromeTabsProbedProfiles` | {'int': 9676} |
| `chromeUtilityPssKb` | {'int': 9676} |
| `desktopPssKb` | {'int': 9676} |
| `hostPssKb` | {'int': 9676} |
| `kind` | {'str': 9676} |
| `memAvailableKb` | {'int': 9676} |
| `memTotalKb` | {'int': 9676} |
| `otherPssKb` | {'int': 9676} |
| `processes` | {'int': 9676} |
| `pssFallbackProcesses` | {'int': 9676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 222} |
| `kind` | {'str': 222} |
| `source` | {'str': 222} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
