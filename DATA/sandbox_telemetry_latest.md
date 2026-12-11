# sandbox_telemetry_parse — 2026-12-11 05:06:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4034566 lines=8961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8908 |
| `store_fuse_start` | 35 |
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
| `chromeBrowserPssKb` | {'int': 8908} |
| `chromeGpuPssKb` | {'int': 8908} |
| `chromeOtherPssKb` | {'int': 8908} |
| `chromeProcesses` | {'int': 8908} |
| `chromeProfiles` | {'int': 8908} |
| `chromeRendererMaxPssKb` | {'int': 8908} |
| `chromeRendererPssKb` | {'int': 8908} |
| `chromeRenderers` | {'int': 8908} |
| `chromeTabs` | {'int': 8908} |
| `chromeTabsProbedProfiles` | {'int': 8908} |
| `chromeUtilityPssKb` | {'int': 8908} |
| `desktopPssKb` | {'int': 8908} |
| `hostPssKb` | {'int': 8908} |
| `kind` | {'str': 8908} |
| `memAvailableKb` | {'int': 8908} |
| `memTotalKb` | {'int': 8908} |
| `otherPssKb` | {'int': 8908} |
| `processes` | {'int': 8908} |
| `pssFallbackProcesses` | {'int': 8908} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 35} |
| `kind` | {'str': 35} |
| `source` | {'str': 35} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
