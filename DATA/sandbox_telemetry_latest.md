# sandbox_telemetry_parse — 2026-12-09 13:37:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3245240 lines=7185
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7171 |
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
| `chromeBrowserPssKb` | {'int': 7171} |
| `chromeGpuPssKb` | {'int': 7171} |
| `chromeOtherPssKb` | {'int': 7171} |
| `chromeProcesses` | {'int': 7171} |
| `chromeProfiles` | {'int': 7171} |
| `chromeRendererMaxPssKb` | {'int': 7171} |
| `chromeRendererPssKb` | {'int': 7171} |
| `chromeRenderers` | {'int': 7171} |
| `chromeTabs` | {'int': 7171} |
| `chromeTabsProbedProfiles` | {'int': 7171} |
| `chromeUtilityPssKb` | {'int': 7171} |
| `desktopPssKb` | {'int': 7171} |
| `hostPssKb` | {'int': 7171} |
| `kind` | {'str': 7171} |
| `memAvailableKb` | {'int': 7171} |
| `memTotalKb` | {'int': 7171} |
| `otherPssKb` | {'int': 7171} |
| `processes` | {'int': 7171} |
| `pssFallbackProcesses` | {'int': 7171} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
