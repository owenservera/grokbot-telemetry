# sandbox_telemetry_parse — 2026-12-12 15:52:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4638023 lines=10577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10187 |
| `store_fuse_start` | 372 |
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
| `chromeBrowserPssKb` | {'int': 10187} |
| `chromeGpuPssKb` | {'int': 10187} |
| `chromeOtherPssKb` | {'int': 10187} |
| `chromeProcesses` | {'int': 10187} |
| `chromeProfiles` | {'int': 10187} |
| `chromeRendererMaxPssKb` | {'int': 10187} |
| `chromeRendererPssKb` | {'int': 10187} |
| `chromeRenderers` | {'int': 10187} |
| `chromeTabs` | {'int': 10187} |
| `chromeTabsProbedProfiles` | {'int': 10187} |
| `chromeUtilityPssKb` | {'int': 10187} |
| `desktopPssKb` | {'int': 10187} |
| `hostPssKb` | {'int': 10187} |
| `kind` | {'str': 10187} |
| `memAvailableKb` | {'int': 10187} |
| `memTotalKb` | {'int': 10187} |
| `otherPssKb` | {'int': 10187} |
| `processes` | {'int': 10187} |
| `pssFallbackProcesses` | {'int': 10187} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 372} |
| `kind` | {'str': 372} |
| `source` | {'str': 372} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
