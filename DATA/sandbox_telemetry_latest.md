# sandbox_telemetry_parse — 2026-12-11 23:10:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4357204 lines=9809
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9595 |
| `store_fuse_start` | 196 |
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
| `chromeBrowserPssKb` | {'int': 9595} |
| `chromeGpuPssKb` | {'int': 9595} |
| `chromeOtherPssKb` | {'int': 9595} |
| `chromeProcesses` | {'int': 9595} |
| `chromeProfiles` | {'int': 9595} |
| `chromeRendererMaxPssKb` | {'int': 9595} |
| `chromeRendererPssKb` | {'int': 9595} |
| `chromeRenderers` | {'int': 9595} |
| `chromeTabs` | {'int': 9595} |
| `chromeTabsProbedProfiles` | {'int': 9595} |
| `chromeUtilityPssKb` | {'int': 9595} |
| `desktopPssKb` | {'int': 9595} |
| `hostPssKb` | {'int': 9595} |
| `kind` | {'str': 9595} |
| `memAvailableKb` | {'int': 9595} |
| `memTotalKb` | {'int': 9595} |
| `otherPssKb` | {'int': 9595} |
| `processes` | {'int': 9595} |
| `pssFallbackProcesses` | {'int': 9595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 196} |
| `kind` | {'str': 196} |
| `source` | {'str': 196} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
