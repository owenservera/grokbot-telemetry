# sandbox_telemetry_parse — 2026-11-29 17:33:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1492448 lines=3305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3297 |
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
| `chromeBrowserPssKb` | {'int': 3297} |
| `chromeGpuPssKb` | {'int': 3297} |
| `chromeOtherPssKb` | {'int': 3297} |
| `chromeProcesses` | {'int': 3297} |
| `chromeProfiles` | {'int': 3297} |
| `chromeRendererMaxPssKb` | {'int': 3297} |
| `chromeRendererPssKb` | {'int': 3297} |
| `chromeRenderers` | {'int': 3297} |
| `chromeTabs` | {'int': 3297} |
| `chromeTabsProbedProfiles` | {'int': 3297} |
| `chromeUtilityPssKb` | {'int': 3297} |
| `desktopPssKb` | {'int': 3297} |
| `hostPssKb` | {'int': 3297} |
| `kind` | {'str': 3297} |
| `memAvailableKb` | {'int': 3297} |
| `memTotalKb` | {'int': 3297} |
| `otherPssKb` | {'int': 3297} |
| `processes` | {'int': 3297} |
| `pssFallbackProcesses` | {'int': 3297} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
