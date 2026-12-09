# sandbox_telemetry_parse — 2026-12-09 12:17:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3217201 lines=7123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7109 |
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
| `chromeBrowserPssKb` | {'int': 7109} |
| `chromeGpuPssKb` | {'int': 7109} |
| `chromeOtherPssKb` | {'int': 7109} |
| `chromeProcesses` | {'int': 7109} |
| `chromeProfiles` | {'int': 7109} |
| `chromeRendererMaxPssKb` | {'int': 7109} |
| `chromeRendererPssKb` | {'int': 7109} |
| `chromeRenderers` | {'int': 7109} |
| `chromeTabs` | {'int': 7109} |
| `chromeTabsProbedProfiles` | {'int': 7109} |
| `chromeUtilityPssKb` | {'int': 7109} |
| `desktopPssKb` | {'int': 7109} |
| `hostPssKb` | {'int': 7109} |
| `kind` | {'str': 7109} |
| `memAvailableKb` | {'int': 7109} |
| `memTotalKb` | {'int': 7109} |
| `otherPssKb` | {'int': 7109} |
| `processes` | {'int': 7109} |
| `pssFallbackProcesses` | {'int': 7109} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
