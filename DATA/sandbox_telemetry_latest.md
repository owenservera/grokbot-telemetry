# sandbox_telemetry_parse — 2026-12-01 20:21:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2457466 lines=5440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5430 |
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
| `chromeBrowserPssKb` | {'int': 5430} |
| `chromeGpuPssKb` | {'int': 5430} |
| `chromeOtherPssKb` | {'int': 5430} |
| `chromeProcesses` | {'int': 5430} |
| `chromeProfiles` | {'int': 5430} |
| `chromeRendererMaxPssKb` | {'int': 5430} |
| `chromeRendererPssKb` | {'int': 5430} |
| `chromeRenderers` | {'int': 5430} |
| `chromeTabs` | {'int': 5430} |
| `chromeTabsProbedProfiles` | {'int': 5430} |
| `chromeUtilityPssKb` | {'int': 5430} |
| `desktopPssKb` | {'int': 5430} |
| `hostPssKb` | {'int': 5430} |
| `kind` | {'str': 5430} |
| `memAvailableKb` | {'int': 5430} |
| `memTotalKb` | {'int': 5430} |
| `otherPssKb` | {'int': 5430} |
| `processes` | {'int': 5430} |
| `pssFallbackProcesses` | {'int': 5430} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
