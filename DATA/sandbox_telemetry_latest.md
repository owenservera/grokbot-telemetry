# sandbox_telemetry_parse — 2026-12-04 23:21:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1094993 lines=2431
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2419 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2419} |
| `chromeGpuPssKb` | {'int': 2419} |
| `chromeOtherPssKb` | {'int': 2419} |
| `chromeProcesses` | {'int': 2419} |
| `chromeProfiles` | {'int': 2419} |
| `chromeRendererMaxPssKb` | {'int': 2419} |
| `chromeRendererPssKb` | {'int': 2419} |
| `chromeRenderers` | {'int': 2419} |
| `chromeTabs` | {'int': 2419} |
| `chromeTabsProbedProfiles` | {'int': 2419} |
| `chromeUtilityPssKb` | {'int': 2419} |
| `desktopPssKb` | {'int': 2419} |
| `hostPssKb` | {'int': 2419} |
| `kind` | {'str': 2419} |
| `memAvailableKb` | {'int': 2419} |
| `memTotalKb` | {'int': 2419} |
| `otherPssKb` | {'int': 2419} |
| `processes` | {'int': 2419} |
| `pssFallbackProcesses` | {'int': 2419} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
