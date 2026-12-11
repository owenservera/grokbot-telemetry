# sandbox_telemetry_parse — 2026-12-11 19:13:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4287613 lines=9625
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9447 |
| `store_fuse_start` | 160 |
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
| `chromeBrowserPssKb` | {'int': 9447} |
| `chromeGpuPssKb` | {'int': 9447} |
| `chromeOtherPssKb` | {'int': 9447} |
| `chromeProcesses` | {'int': 9447} |
| `chromeProfiles` | {'int': 9447} |
| `chromeRendererMaxPssKb` | {'int': 9447} |
| `chromeRendererPssKb` | {'int': 9447} |
| `chromeRenderers` | {'int': 9447} |
| `chromeTabs` | {'int': 9447} |
| `chromeTabsProbedProfiles` | {'int': 9447} |
| `chromeUtilityPssKb` | {'int': 9447} |
| `desktopPssKb` | {'int': 9447} |
| `hostPssKb` | {'int': 9447} |
| `kind` | {'str': 9447} |
| `memAvailableKb` | {'int': 9447} |
| `memTotalKb` | {'int': 9447} |
| `otherPssKb` | {'int': 9447} |
| `processes` | {'int': 9447} |
| `pssFallbackProcesses` | {'int': 9447} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 160} |
| `kind` | {'str': 160} |
| `source` | {'str': 160} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
