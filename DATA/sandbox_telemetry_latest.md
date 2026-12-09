# sandbox_telemetry_parse — 2026-12-09 05:40:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3086965 lines=6835
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6821 |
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
| `chromeBrowserPssKb` | {'int': 6821} |
| `chromeGpuPssKb` | {'int': 6821} |
| `chromeOtherPssKb` | {'int': 6821} |
| `chromeProcesses` | {'int': 6821} |
| `chromeProfiles` | {'int': 6821} |
| `chromeRendererMaxPssKb` | {'int': 6821} |
| `chromeRendererPssKb` | {'int': 6821} |
| `chromeRenderers` | {'int': 6821} |
| `chromeTabs` | {'int': 6821} |
| `chromeTabsProbedProfiles` | {'int': 6821} |
| `chromeUtilityPssKb` | {'int': 6821} |
| `desktopPssKb` | {'int': 6821} |
| `hostPssKb` | {'int': 6821} |
| `kind` | {'str': 6821} |
| `memAvailableKb` | {'int': 6821} |
| `memTotalKb` | {'int': 6821} |
| `otherPssKb` | {'int': 6821} |
| `processes` | {'int': 6821} |
| `pssFallbackProcesses` | {'int': 6821} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
