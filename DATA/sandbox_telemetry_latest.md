# sandbox_telemetry_parse — 2026-12-11 08:13:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4091285 lines=9109
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9029 |
| `store_fuse_start` | 62 |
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
| `chromeBrowserPssKb` | {'int': 9029} |
| `chromeGpuPssKb` | {'int': 9029} |
| `chromeOtherPssKb` | {'int': 9029} |
| `chromeProcesses` | {'int': 9029} |
| `chromeProfiles` | {'int': 9029} |
| `chromeRendererMaxPssKb` | {'int': 9029} |
| `chromeRendererPssKb` | {'int': 9029} |
| `chromeRenderers` | {'int': 9029} |
| `chromeTabs` | {'int': 9029} |
| `chromeTabsProbedProfiles` | {'int': 9029} |
| `chromeUtilityPssKb` | {'int': 9029} |
| `desktopPssKb` | {'int': 9029} |
| `hostPssKb` | {'int': 9029} |
| `kind` | {'str': 9029} |
| `memAvailableKb` | {'int': 9029} |
| `memTotalKb` | {'int': 9029} |
| `otherPssKb` | {'int': 9029} |
| `processes` | {'int': 9029} |
| `pssFallbackProcesses` | {'int': 9029} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 62} |
| `kind` | {'str': 62} |
| `source` | {'str': 62} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
