# sandbox_telemetry_parse — 2026-12-11 18:15:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4271028 lines=9580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9412 |
| `store_fuse_start` | 150 |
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
| `chromeBrowserPssKb` | {'int': 9412} |
| `chromeGpuPssKb` | {'int': 9412} |
| `chromeOtherPssKb` | {'int': 9412} |
| `chromeProcesses` | {'int': 9412} |
| `chromeProfiles` | {'int': 9412} |
| `chromeRendererMaxPssKb` | {'int': 9412} |
| `chromeRendererPssKb` | {'int': 9412} |
| `chromeRenderers` | {'int': 9412} |
| `chromeTabs` | {'int': 9412} |
| `chromeTabsProbedProfiles` | {'int': 9412} |
| `chromeUtilityPssKb` | {'int': 9412} |
| `desktopPssKb` | {'int': 9412} |
| `hostPssKb` | {'int': 9412} |
| `kind` | {'str': 9412} |
| `memAvailableKb` | {'int': 9412} |
| `memTotalKb` | {'int': 9412} |
| `otherPssKb` | {'int': 9412} |
| `processes` | {'int': 9412} |
| `pssFallbackProcesses` | {'int': 9412} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 150} |
| `kind` | {'str': 150} |
| `source` | {'str': 150} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
