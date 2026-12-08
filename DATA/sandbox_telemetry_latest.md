# sandbox_telemetry_parse — 2026-12-08 21:32:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2922332 lines=6471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6457 |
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
| `chromeBrowserPssKb` | {'int': 6457} |
| `chromeGpuPssKb` | {'int': 6457} |
| `chromeOtherPssKb` | {'int': 6457} |
| `chromeProcesses` | {'int': 6457} |
| `chromeProfiles` | {'int': 6457} |
| `chromeRendererMaxPssKb` | {'int': 6457} |
| `chromeRendererPssKb` | {'int': 6457} |
| `chromeRenderers` | {'int': 6457} |
| `chromeTabs` | {'int': 6457} |
| `chromeTabsProbedProfiles` | {'int': 6457} |
| `chromeUtilityPssKb` | {'int': 6457} |
| `desktopPssKb` | {'int': 6457} |
| `hostPssKb` | {'int': 6457} |
| `kind` | {'str': 6457} |
| `memAvailableKb` | {'int': 6457} |
| `memTotalKb` | {'int': 6457} |
| `otherPssKb` | {'int': 6457} |
| `processes` | {'int': 6457} |
| `pssFallbackProcesses` | {'int': 6457} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
