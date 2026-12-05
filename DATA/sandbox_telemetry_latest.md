# sandbox_telemetry_parse — 2026-12-05 03:10:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1166434 lines=2589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2577 |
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
| `chromeBrowserPssKb` | {'int': 2577} |
| `chromeGpuPssKb` | {'int': 2577} |
| `chromeOtherPssKb` | {'int': 2577} |
| `chromeProcesses` | {'int': 2577} |
| `chromeProfiles` | {'int': 2577} |
| `chromeRendererMaxPssKb` | {'int': 2577} |
| `chromeRendererPssKb` | {'int': 2577} |
| `chromeRenderers` | {'int': 2577} |
| `chromeTabs` | {'int': 2577} |
| `chromeTabsProbedProfiles` | {'int': 2577} |
| `chromeUtilityPssKb` | {'int': 2577} |
| `desktopPssKb` | {'int': 2577} |
| `hostPssKb` | {'int': 2577} |
| `kind` | {'str': 2577} |
| `memAvailableKb` | {'int': 2577} |
| `memTotalKb` | {'int': 2577} |
| `otherPssKb` | {'int': 2577} |
| `processes` | {'int': 2577} |
| `pssFallbackProcesses` | {'int': 2577} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
