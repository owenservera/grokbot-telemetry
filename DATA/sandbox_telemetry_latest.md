# sandbox_telemetry_parse — 2026-11-29 22:10:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1581170 lines=3501
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3493 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3493} |
| `chromeGpuPssKb` | {'int': 3493} |
| `chromeOtherPssKb` | {'int': 3493} |
| `chromeProcesses` | {'int': 3493} |
| `chromeProfiles` | {'int': 3493} |
| `chromeRendererMaxPssKb` | {'int': 3493} |
| `chromeRendererPssKb` | {'int': 3493} |
| `chromeRenderers` | {'int': 3493} |
| `chromeTabs` | {'int': 3493} |
| `chromeTabsProbedProfiles` | {'int': 3493} |
| `chromeUtilityPssKb` | {'int': 3493} |
| `desktopPssKb` | {'int': 3493} |
| `hostPssKb` | {'int': 3493} |
| `kind` | {'str': 3493} |
| `memAvailableKb` | {'int': 3493} |
| `memTotalKb` | {'int': 3493} |
| `otherPssKb` | {'int': 3493} |
| `processes` | {'int': 3493} |
| `pssFallbackProcesses` | {'int': 3493} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
