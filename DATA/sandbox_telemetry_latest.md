# sandbox_telemetry_parse — 2026-12-08 19:18:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2879361 lines=6376
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6362 |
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
| `chromeBrowserPssKb` | {'int': 6362} |
| `chromeGpuPssKb` | {'int': 6362} |
| `chromeOtherPssKb` | {'int': 6362} |
| `chromeProcesses` | {'int': 6362} |
| `chromeProfiles` | {'int': 6362} |
| `chromeRendererMaxPssKb` | {'int': 6362} |
| `chromeRendererPssKb` | {'int': 6362} |
| `chromeRenderers` | {'int': 6362} |
| `chromeTabs` | {'int': 6362} |
| `chromeTabsProbedProfiles` | {'int': 6362} |
| `chromeUtilityPssKb` | {'int': 6362} |
| `desktopPssKb` | {'int': 6362} |
| `hostPssKb` | {'int': 6362} |
| `kind` | {'str': 6362} |
| `memAvailableKb` | {'int': 6362} |
| `memTotalKb` | {'int': 6362} |
| `otherPssKb` | {'int': 6362} |
| `processes` | {'int': 6362} |
| `pssFallbackProcesses` | {'int': 6362} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
