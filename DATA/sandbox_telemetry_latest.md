# sandbox_telemetry_parse — 2026-12-05 06:15:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1213902 lines=2694
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2682 |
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
| `chromeBrowserPssKb` | {'int': 2682} |
| `chromeGpuPssKb` | {'int': 2682} |
| `chromeOtherPssKb` | {'int': 2682} |
| `chromeProcesses` | {'int': 2682} |
| `chromeProfiles` | {'int': 2682} |
| `chromeRendererMaxPssKb` | {'int': 2682} |
| `chromeRendererPssKb` | {'int': 2682} |
| `chromeRenderers` | {'int': 2682} |
| `chromeTabs` | {'int': 2682} |
| `chromeTabsProbedProfiles` | {'int': 2682} |
| `chromeUtilityPssKb` | {'int': 2682} |
| `desktopPssKb` | {'int': 2682} |
| `hostPssKb` | {'int': 2682} |
| `kind` | {'str': 2682} |
| `memAvailableKb` | {'int': 2682} |
| `memTotalKb` | {'int': 2682} |
| `otherPssKb` | {'int': 2682} |
| `processes` | {'int': 2682} |
| `pssFallbackProcesses` | {'int': 2682} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
