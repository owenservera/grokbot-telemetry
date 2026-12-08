# sandbox_telemetry_parse — 2026-12-08 22:34:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2946330 lines=6524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6510 |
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
| `chromeBrowserPssKb` | {'int': 6510} |
| `chromeGpuPssKb` | {'int': 6510} |
| `chromeOtherPssKb` | {'int': 6510} |
| `chromeProcesses` | {'int': 6510} |
| `chromeProfiles` | {'int': 6510} |
| `chromeRendererMaxPssKb` | {'int': 6510} |
| `chromeRendererPssKb` | {'int': 6510} |
| `chromeRenderers` | {'int': 6510} |
| `chromeTabs` | {'int': 6510} |
| `chromeTabsProbedProfiles` | {'int': 6510} |
| `chromeUtilityPssKb` | {'int': 6510} |
| `desktopPssKb` | {'int': 6510} |
| `hostPssKb` | {'int': 6510} |
| `kind` | {'str': 6510} |
| `memAvailableKb` | {'int': 6510} |
| `memTotalKb` | {'int': 6510} |
| `otherPssKb` | {'int': 6510} |
| `processes` | {'int': 6510} |
| `pssFallbackProcesses` | {'int': 6510} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
