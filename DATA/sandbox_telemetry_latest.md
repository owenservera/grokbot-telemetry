# sandbox_telemetry_parse — 2026-12-11 05:26:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4042023 lines=8980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8924 |
| `store_fuse_start` | 38 |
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
| `chromeBrowserPssKb` | {'int': 8924} |
| `chromeGpuPssKb` | {'int': 8924} |
| `chromeOtherPssKb` | {'int': 8924} |
| `chromeProcesses` | {'int': 8924} |
| `chromeProfiles` | {'int': 8924} |
| `chromeRendererMaxPssKb` | {'int': 8924} |
| `chromeRendererPssKb` | {'int': 8924} |
| `chromeRenderers` | {'int': 8924} |
| `chromeTabs` | {'int': 8924} |
| `chromeTabsProbedProfiles` | {'int': 8924} |
| `chromeUtilityPssKb` | {'int': 8924} |
| `desktopPssKb` | {'int': 8924} |
| `hostPssKb` | {'int': 8924} |
| `kind` | {'str': 8924} |
| `memAvailableKb` | {'int': 8924} |
| `memTotalKb` | {'int': 8924} |
| `otherPssKb` | {'int': 8924} |
| `processes` | {'int': 8924} |
| `pssFallbackProcesses` | {'int': 8924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 38} |
| `kind` | {'str': 38} |
| `source` | {'str': 38} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
