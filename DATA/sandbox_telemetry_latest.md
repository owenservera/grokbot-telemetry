# sandbox_telemetry_parse — 2026-12-12 03:10:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4419117 lines=9981
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9725 |
| `store_fuse_start` | 238 |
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
| `chromeBrowserPssKb` | {'int': 9725} |
| `chromeGpuPssKb` | {'int': 9725} |
| `chromeOtherPssKb` | {'int': 9725} |
| `chromeProcesses` | {'int': 9725} |
| `chromeProfiles` | {'int': 9725} |
| `chromeRendererMaxPssKb` | {'int': 9725} |
| `chromeRendererPssKb` | {'int': 9725} |
| `chromeRenderers` | {'int': 9725} |
| `chromeTabs` | {'int': 9725} |
| `chromeTabsProbedProfiles` | {'int': 9725} |
| `chromeUtilityPssKb` | {'int': 9725} |
| `desktopPssKb` | {'int': 9725} |
| `hostPssKb` | {'int': 9725} |
| `kind` | {'str': 9725} |
| `memAvailableKb` | {'int': 9725} |
| `memTotalKb` | {'int': 9725} |
| `otherPssKb` | {'int': 9725} |
| `processes` | {'int': 9725} |
| `pssFallbackProcesses` | {'int': 9725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 238} |
| `kind` | {'str': 238} |
| `source` | {'str': 238} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
