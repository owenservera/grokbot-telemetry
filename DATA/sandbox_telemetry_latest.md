# sandbox_telemetry_parse — 2026-12-05 05:59:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1210286 lines=2686
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2674 |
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
| `chromeBrowserPssKb` | {'int': 2674} |
| `chromeGpuPssKb` | {'int': 2674} |
| `chromeOtherPssKb` | {'int': 2674} |
| `chromeProcesses` | {'int': 2674} |
| `chromeProfiles` | {'int': 2674} |
| `chromeRendererMaxPssKb` | {'int': 2674} |
| `chromeRendererPssKb` | {'int': 2674} |
| `chromeRenderers` | {'int': 2674} |
| `chromeTabs` | {'int': 2674} |
| `chromeTabsProbedProfiles` | {'int': 2674} |
| `chromeUtilityPssKb` | {'int': 2674} |
| `desktopPssKb` | {'int': 2674} |
| `hostPssKb` | {'int': 2674} |
| `kind` | {'str': 2674} |
| `memAvailableKb` | {'int': 2674} |
| `memTotalKb` | {'int': 2674} |
| `otherPssKb` | {'int': 2674} |
| `processes` | {'int': 2674} |
| `pssFallbackProcesses` | {'int': 2674} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
