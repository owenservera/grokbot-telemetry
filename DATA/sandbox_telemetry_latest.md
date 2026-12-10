# sandbox_telemetry_parse — 2026-12-10 15:48:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3775018 lines=8357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8341 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8341} |
| `chromeGpuPssKb` | {'int': 8341} |
| `chromeOtherPssKb` | {'int': 8341} |
| `chromeProcesses` | {'int': 8341} |
| `chromeProfiles` | {'int': 8341} |
| `chromeRendererMaxPssKb` | {'int': 8341} |
| `chromeRendererPssKb` | {'int': 8341} |
| `chromeRenderers` | {'int': 8341} |
| `chromeTabs` | {'int': 8341} |
| `chromeTabsProbedProfiles` | {'int': 8341} |
| `chromeUtilityPssKb` | {'int': 8341} |
| `desktopPssKb` | {'int': 8341} |
| `hostPssKb` | {'int': 8341} |
| `kind` | {'str': 8341} |
| `memAvailableKb` | {'int': 8341} |
| `memTotalKb` | {'int': 8341} |
| `otherPssKb` | {'int': 8341} |
| `processes` | {'int': 8341} |
| `pssFallbackProcesses` | {'int': 8341} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
