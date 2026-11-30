# sandbox_telemetry_parse — 2026-11-30 16:02:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1930454 lines=4273
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4265 |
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
| `chromeBrowserPssKb` | {'int': 4265} |
| `chromeGpuPssKb` | {'int': 4265} |
| `chromeOtherPssKb` | {'int': 4265} |
| `chromeProcesses` | {'int': 4265} |
| `chromeProfiles` | {'int': 4265} |
| `chromeRendererMaxPssKb` | {'int': 4265} |
| `chromeRendererPssKb` | {'int': 4265} |
| `chromeRenderers` | {'int': 4265} |
| `chromeTabs` | {'int': 4265} |
| `chromeTabsProbedProfiles` | {'int': 4265} |
| `chromeUtilityPssKb` | {'int': 4265} |
| `desktopPssKb` | {'int': 4265} |
| `hostPssKb` | {'int': 4265} |
| `kind` | {'str': 4265} |
| `memAvailableKb` | {'int': 4265} |
| `memTotalKb` | {'int': 4265} |
| `otherPssKb` | {'int': 4265} |
| `processes` | {'int': 4265} |
| `pssFallbackProcesses` | {'int': 4265} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
