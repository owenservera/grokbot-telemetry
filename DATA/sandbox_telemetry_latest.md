# sandbox_telemetry_parse — 2026-12-08 17:50:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2854931 lines=6322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6308 |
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
| `chromeBrowserPssKb` | {'int': 6308} |
| `chromeGpuPssKb` | {'int': 6308} |
| `chromeOtherPssKb` | {'int': 6308} |
| `chromeProcesses` | {'int': 6308} |
| `chromeProfiles` | {'int': 6308} |
| `chromeRendererMaxPssKb` | {'int': 6308} |
| `chromeRendererPssKb` | {'int': 6308} |
| `chromeRenderers` | {'int': 6308} |
| `chromeTabs` | {'int': 6308} |
| `chromeTabsProbedProfiles` | {'int': 6308} |
| `chromeUtilityPssKb` | {'int': 6308} |
| `desktopPssKb` | {'int': 6308} |
| `hostPssKb` | {'int': 6308} |
| `kind` | {'str': 6308} |
| `memAvailableKb` | {'int': 6308} |
| `memTotalKb` | {'int': 6308} |
| `otherPssKb` | {'int': 6308} |
| `processes` | {'int': 6308} |
| `pssFallbackProcesses` | {'int': 6308} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
