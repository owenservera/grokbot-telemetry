# sandbox_telemetry_parse — 2026-12-10 18:34:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3830414 lines=8481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8463 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8463} |
| `chromeGpuPssKb` | {'int': 8463} |
| `chromeOtherPssKb` | {'int': 8463} |
| `chromeProcesses` | {'int': 8463} |
| `chromeProfiles` | {'int': 8463} |
| `chromeRendererMaxPssKb` | {'int': 8463} |
| `chromeRendererPssKb` | {'int': 8463} |
| `chromeRenderers` | {'int': 8463} |
| `chromeTabs` | {'int': 8463} |
| `chromeTabsProbedProfiles` | {'int': 8463} |
| `chromeUtilityPssKb` | {'int': 8463} |
| `desktopPssKb` | {'int': 8463} |
| `hostPssKb` | {'int': 8463} |
| `kind` | {'str': 8463} |
| `memAvailableKb` | {'int': 8463} |
| `memTotalKb` | {'int': 8463} |
| `otherPssKb` | {'int': 8463} |
| `processes` | {'int': 8463} |
| `pssFallbackProcesses` | {'int': 8463} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
