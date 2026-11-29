# sandbox_telemetry_parse — 2026-11-29 20:02:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1540442 lines=3411
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3403 |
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
| `chromeBrowserPssKb` | {'int': 3403} |
| `chromeGpuPssKb` | {'int': 3403} |
| `chromeOtherPssKb` | {'int': 3403} |
| `chromeProcesses` | {'int': 3403} |
| `chromeProfiles` | {'int': 3403} |
| `chromeRendererMaxPssKb` | {'int': 3403} |
| `chromeRendererPssKb` | {'int': 3403} |
| `chromeRenderers` | {'int': 3403} |
| `chromeTabs` | {'int': 3403} |
| `chromeTabsProbedProfiles` | {'int': 3403} |
| `chromeUtilityPssKb` | {'int': 3403} |
| `desktopPssKb` | {'int': 3403} |
| `hostPssKb` | {'int': 3403} |
| `kind` | {'str': 3403} |
| `memAvailableKb` | {'int': 3403} |
| `memTotalKb` | {'int': 3403} |
| `otherPssKb` | {'int': 3403} |
| `processes` | {'int': 3403} |
| `pssFallbackProcesses` | {'int': 3403} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
