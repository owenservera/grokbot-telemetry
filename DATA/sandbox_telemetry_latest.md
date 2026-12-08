# sandbox_telemetry_parse — 2026-12-08 13:00:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2764734 lines=6121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6109 |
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
| `chromeBrowserPssKb` | {'int': 6109} |
| `chromeGpuPssKb` | {'int': 6109} |
| `chromeOtherPssKb` | {'int': 6109} |
| `chromeProcesses` | {'int': 6109} |
| `chromeProfiles` | {'int': 6109} |
| `chromeRendererMaxPssKb` | {'int': 6109} |
| `chromeRendererPssKb` | {'int': 6109} |
| `chromeRenderers` | {'int': 6109} |
| `chromeTabs` | {'int': 6109} |
| `chromeTabsProbedProfiles` | {'int': 6109} |
| `chromeUtilityPssKb` | {'int': 6109} |
| `desktopPssKb` | {'int': 6109} |
| `hostPssKb` | {'int': 6109} |
| `kind` | {'str': 6109} |
| `memAvailableKb` | {'int': 6109} |
| `memTotalKb` | {'int': 6109} |
| `otherPssKb` | {'int': 6109} |
| `processes` | {'int': 6109} |
| `pssFallbackProcesses` | {'int': 6109} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
