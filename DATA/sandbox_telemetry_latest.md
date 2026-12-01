# sandbox_telemetry_parse — 2026-12-01 20:32:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2461988 lines=5450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5440 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5440} |
| `chromeGpuPssKb` | {'int': 5440} |
| `chromeOtherPssKb` | {'int': 5440} |
| `chromeProcesses` | {'int': 5440} |
| `chromeProfiles` | {'int': 5440} |
| `chromeRendererMaxPssKb` | {'int': 5440} |
| `chromeRendererPssKb` | {'int': 5440} |
| `chromeRenderers` | {'int': 5440} |
| `chromeTabs` | {'int': 5440} |
| `chromeTabsProbedProfiles` | {'int': 5440} |
| `chromeUtilityPssKb` | {'int': 5440} |
| `desktopPssKb` | {'int': 5440} |
| `hostPssKb` | {'int': 5440} |
| `kind` | {'str': 5440} |
| `memAvailableKb` | {'int': 5440} |
| `memTotalKb` | {'int': 5440} |
| `otherPssKb` | {'int': 5440} |
| `processes` | {'int': 5440} |
| `pssFallbackProcesses` | {'int': 5440} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
