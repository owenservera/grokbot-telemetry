# sandbox_telemetry_parse — 2026-12-12 11:06:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4552524 lines=10347
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10006 |
| `store_fuse_start` | 323 |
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
| `chromeBrowserPssKb` | {'int': 10006} |
| `chromeGpuPssKb` | {'int': 10006} |
| `chromeOtherPssKb` | {'int': 10006} |
| `chromeProcesses` | {'int': 10006} |
| `chromeProfiles` | {'int': 10006} |
| `chromeRendererMaxPssKb` | {'int': 10006} |
| `chromeRendererPssKb` | {'int': 10006} |
| `chromeRenderers` | {'int': 10006} |
| `chromeTabs` | {'int': 10006} |
| `chromeTabsProbedProfiles` | {'int': 10006} |
| `chromeUtilityPssKb` | {'int': 10006} |
| `desktopPssKb` | {'int': 10006} |
| `hostPssKb` | {'int': 10006} |
| `kind` | {'str': 10006} |
| `memAvailableKb` | {'int': 10006} |
| `memTotalKb` | {'int': 10006} |
| `otherPssKb` | {'int': 10006} |
| `processes` | {'int': 10006} |
| `pssFallbackProcesses` | {'int': 10006} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 323} |
| `kind` | {'str': 323} |
| `source` | {'str': 323} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
