# sandbox_telemetry_parse — 2026-12-11 12:56:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4175742 lines=9330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9209 |
| `store_fuse_start` | 103 |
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
| `chromeBrowserPssKb` | {'int': 9209} |
| `chromeGpuPssKb` | {'int': 9209} |
| `chromeOtherPssKb` | {'int': 9209} |
| `chromeProcesses` | {'int': 9209} |
| `chromeProfiles` | {'int': 9209} |
| `chromeRendererMaxPssKb` | {'int': 9209} |
| `chromeRendererPssKb` | {'int': 9209} |
| `chromeRenderers` | {'int': 9209} |
| `chromeTabs` | {'int': 9209} |
| `chromeTabsProbedProfiles` | {'int': 9209} |
| `chromeUtilityPssKb` | {'int': 9209} |
| `desktopPssKb` | {'int': 9209} |
| `hostPssKb` | {'int': 9209} |
| `kind` | {'str': 9209} |
| `memAvailableKb` | {'int': 9209} |
| `memTotalKb` | {'int': 9209} |
| `otherPssKb` | {'int': 9209} |
| `processes` | {'int': 9209} |
| `pssFallbackProcesses` | {'int': 9209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 103} |
| `kind` | {'str': 103} |
| `source` | {'str': 103} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
