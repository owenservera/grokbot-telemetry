# sandbox_telemetry_parse — 2026-12-10 20:21:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3868458 lines=8565
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8547 |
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
| `chromeBrowserPssKb` | {'int': 8547} |
| `chromeGpuPssKb` | {'int': 8547} |
| `chromeOtherPssKb` | {'int': 8547} |
| `chromeProcesses` | {'int': 8547} |
| `chromeProfiles` | {'int': 8547} |
| `chromeRendererMaxPssKb` | {'int': 8547} |
| `chromeRendererPssKb` | {'int': 8547} |
| `chromeRenderers` | {'int': 8547} |
| `chromeTabs` | {'int': 8547} |
| `chromeTabsProbedProfiles` | {'int': 8547} |
| `chromeUtilityPssKb` | {'int': 8547} |
| `desktopPssKb` | {'int': 8547} |
| `hostPssKb` | {'int': 8547} |
| `kind` | {'str': 8547} |
| `memAvailableKb` | {'int': 8547} |
| `memTotalKb` | {'int': 8547} |
| `otherPssKb` | {'int': 8547} |
| `processes` | {'int': 8547} |
| `pssFallbackProcesses` | {'int': 8547} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
