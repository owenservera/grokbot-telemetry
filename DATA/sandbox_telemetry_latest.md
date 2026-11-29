# sandbox_telemetry_parse — 2026-11-29 19:35:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1530941 lines=3390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3382 |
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
| `chromeBrowserPssKb` | {'int': 3382} |
| `chromeGpuPssKb` | {'int': 3382} |
| `chromeOtherPssKb` | {'int': 3382} |
| `chromeProcesses` | {'int': 3382} |
| `chromeProfiles` | {'int': 3382} |
| `chromeRendererMaxPssKb` | {'int': 3382} |
| `chromeRendererPssKb` | {'int': 3382} |
| `chromeRenderers` | {'int': 3382} |
| `chromeTabs` | {'int': 3382} |
| `chromeTabsProbedProfiles` | {'int': 3382} |
| `chromeUtilityPssKb` | {'int': 3382} |
| `desktopPssKb` | {'int': 3382} |
| `hostPssKb` | {'int': 3382} |
| `kind` | {'str': 3382} |
| `memAvailableKb` | {'int': 3382} |
| `memTotalKb` | {'int': 3382} |
| `otherPssKb` | {'int': 3382} |
| `processes` | {'int': 3382} |
| `pssFallbackProcesses` | {'int': 3382} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
