# sandbox_telemetry_parse — 2026-12-08 10:32:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2709536 lines=5999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5987 |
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
| `chromeBrowserPssKb` | {'int': 5987} |
| `chromeGpuPssKb` | {'int': 5987} |
| `chromeOtherPssKb` | {'int': 5987} |
| `chromeProcesses` | {'int': 5987} |
| `chromeProfiles` | {'int': 5987} |
| `chromeRendererMaxPssKb` | {'int': 5987} |
| `chromeRendererPssKb` | {'int': 5987} |
| `chromeRenderers` | {'int': 5987} |
| `chromeTabs` | {'int': 5987} |
| `chromeTabsProbedProfiles` | {'int': 5987} |
| `chromeUtilityPssKb` | {'int': 5987} |
| `desktopPssKb` | {'int': 5987} |
| `hostPssKb` | {'int': 5987} |
| `kind` | {'str': 5987} |
| `memAvailableKb` | {'int': 5987} |
| `memTotalKb` | {'int': 5987} |
| `otherPssKb` | {'int': 5987} |
| `processes` | {'int': 5987} |
| `pssFallbackProcesses` | {'int': 5987} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
