# sandbox_telemetry_parse — 2026-12-11 10:31:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4129636 lines=9213
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9110 |
| `store_fuse_start` | 85 |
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
| `chromeBrowserPssKb` | {'int': 9110} |
| `chromeGpuPssKb` | {'int': 9110} |
| `chromeOtherPssKb` | {'int': 9110} |
| `chromeProcesses` | {'int': 9110} |
| `chromeProfiles` | {'int': 9110} |
| `chromeRendererMaxPssKb` | {'int': 9110} |
| `chromeRendererPssKb` | {'int': 9110} |
| `chromeRenderers` | {'int': 9110} |
| `chromeTabs` | {'int': 9110} |
| `chromeTabsProbedProfiles` | {'int': 9110} |
| `chromeUtilityPssKb` | {'int': 9110} |
| `desktopPssKb` | {'int': 9110} |
| `hostPssKb` | {'int': 9110} |
| `kind` | {'str': 9110} |
| `memAvailableKb` | {'int': 9110} |
| `memTotalKb` | {'int': 9110} |
| `otherPssKb` | {'int': 9110} |
| `processes` | {'int': 9110} |
| `pssFallbackProcesses` | {'int': 9110} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 85} |
| `kind` | {'str': 85} |
| `source` | {'str': 85} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
