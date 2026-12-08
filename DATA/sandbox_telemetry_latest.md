# sandbox_telemetry_parse — 2026-12-08 21:15:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2917359 lines=6460
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6446 |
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
| `chromeBrowserPssKb` | {'int': 6446} |
| `chromeGpuPssKb` | {'int': 6446} |
| `chromeOtherPssKb` | {'int': 6446} |
| `chromeProcesses` | {'int': 6446} |
| `chromeProfiles` | {'int': 6446} |
| `chromeRendererMaxPssKb` | {'int': 6446} |
| `chromeRendererPssKb` | {'int': 6446} |
| `chromeRenderers` | {'int': 6446} |
| `chromeTabs` | {'int': 6446} |
| `chromeTabsProbedProfiles` | {'int': 6446} |
| `chromeUtilityPssKb` | {'int': 6446} |
| `desktopPssKb` | {'int': 6446} |
| `hostPssKb` | {'int': 6446} |
| `kind` | {'str': 6446} |
| `memAvailableKb` | {'int': 6446} |
| `memTotalKb` | {'int': 6446} |
| `otherPssKb` | {'int': 6446} |
| `processes` | {'int': 6446} |
| `pssFallbackProcesses` | {'int': 6446} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
