# sandbox_telemetry_parse — 2026-11-29 23:57:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1616924 lines=3580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3572 |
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
| `chromeBrowserPssKb` | {'int': 3572} |
| `chromeGpuPssKb` | {'int': 3572} |
| `chromeOtherPssKb` | {'int': 3572} |
| `chromeProcesses` | {'int': 3572} |
| `chromeProfiles` | {'int': 3572} |
| `chromeRendererMaxPssKb` | {'int': 3572} |
| `chromeRendererPssKb` | {'int': 3572} |
| `chromeRenderers` | {'int': 3572} |
| `chromeTabs` | {'int': 3572} |
| `chromeTabsProbedProfiles` | {'int': 3572} |
| `chromeUtilityPssKb` | {'int': 3572} |
| `desktopPssKb` | {'int': 3572} |
| `hostPssKb` | {'int': 3572} |
| `kind` | {'str': 3572} |
| `memAvailableKb` | {'int': 3572} |
| `memTotalKb` | {'int': 3572} |
| `otherPssKb` | {'int': 3572} |
| `processes` | {'int': 3572} |
| `pssFallbackProcesses` | {'int': 3572} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
