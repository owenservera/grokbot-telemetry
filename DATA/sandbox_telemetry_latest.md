# sandbox_telemetry_parse — 2026-12-09 13:34:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3244788 lines=7184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7170 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7170} |
| `chromeGpuPssKb` | {'int': 7170} |
| `chromeOtherPssKb` | {'int': 7170} |
| `chromeProcesses` | {'int': 7170} |
| `chromeProfiles` | {'int': 7170} |
| `chromeRendererMaxPssKb` | {'int': 7170} |
| `chromeRendererPssKb` | {'int': 7170} |
| `chromeRenderers` | {'int': 7170} |
| `chromeTabs` | {'int': 7170} |
| `chromeTabsProbedProfiles` | {'int': 7170} |
| `chromeUtilityPssKb` | {'int': 7170} |
| `desktopPssKb` | {'int': 7170} |
| `hostPssKb` | {'int': 7170} |
| `kind` | {'str': 7170} |
| `memAvailableKb` | {'int': 7170} |
| `memTotalKb` | {'int': 7170} |
| `otherPssKb` | {'int': 7170} |
| `processes` | {'int': 7170} |
| `pssFallbackProcesses` | {'int': 7170} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
