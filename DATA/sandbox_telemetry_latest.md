# sandbox_telemetry_parse — 2026-12-10 05:40:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3567152 lines=7898
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7882 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7882} |
| `chromeGpuPssKb` | {'int': 7882} |
| `chromeOtherPssKb` | {'int': 7882} |
| `chromeProcesses` | {'int': 7882} |
| `chromeProfiles` | {'int': 7882} |
| `chromeRendererMaxPssKb` | {'int': 7882} |
| `chromeRendererPssKb` | {'int': 7882} |
| `chromeRenderers` | {'int': 7882} |
| `chromeTabs` | {'int': 7882} |
| `chromeTabsProbedProfiles` | {'int': 7882} |
| `chromeUtilityPssKb` | {'int': 7882} |
| `desktopPssKb` | {'int': 7882} |
| `hostPssKb` | {'int': 7882} |
| `kind` | {'str': 7882} |
| `memAvailableKb` | {'int': 7882} |
| `memTotalKb` | {'int': 7882} |
| `otherPssKb` | {'int': 7882} |
| `processes` | {'int': 7882} |
| `pssFallbackProcesses` | {'int': 7882} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
