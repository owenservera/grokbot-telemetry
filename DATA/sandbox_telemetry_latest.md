# sandbox_telemetry_parse — 2026-12-11 21:09:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4323691 lines=9719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9524 |
| `store_fuse_start` | 177 |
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
| `chromeBrowserPssKb` | {'int': 9524} |
| `chromeGpuPssKb` | {'int': 9524} |
| `chromeOtherPssKb` | {'int': 9524} |
| `chromeProcesses` | {'int': 9524} |
| `chromeProfiles` | {'int': 9524} |
| `chromeRendererMaxPssKb` | {'int': 9524} |
| `chromeRendererPssKb` | {'int': 9524} |
| `chromeRenderers` | {'int': 9524} |
| `chromeTabs` | {'int': 9524} |
| `chromeTabsProbedProfiles` | {'int': 9524} |
| `chromeUtilityPssKb` | {'int': 9524} |
| `desktopPssKb` | {'int': 9524} |
| `hostPssKb` | {'int': 9524} |
| `kind` | {'str': 9524} |
| `memAvailableKb` | {'int': 9524} |
| `memTotalKb` | {'int': 9524} |
| `otherPssKb` | {'int': 9524} |
| `processes` | {'int': 9524} |
| `pssFallbackProcesses` | {'int': 9524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 177} |
| `kind` | {'str': 177} |
| `source` | {'str': 177} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
