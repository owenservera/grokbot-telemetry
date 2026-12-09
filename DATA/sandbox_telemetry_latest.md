# sandbox_telemetry_parse — 2026-12-09 21:40:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3402075 lines=7533
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7517 |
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
| `chromeBrowserPssKb` | {'int': 7517} |
| `chromeGpuPssKb` | {'int': 7517} |
| `chromeOtherPssKb` | {'int': 7517} |
| `chromeProcesses` | {'int': 7517} |
| `chromeProfiles` | {'int': 7517} |
| `chromeRendererMaxPssKb` | {'int': 7517} |
| `chromeRendererPssKb` | {'int': 7517} |
| `chromeRenderers` | {'int': 7517} |
| `chromeTabs` | {'int': 7517} |
| `chromeTabsProbedProfiles` | {'int': 7517} |
| `chromeUtilityPssKb` | {'int': 7517} |
| `desktopPssKb` | {'int': 7517} |
| `hostPssKb` | {'int': 7517} |
| `kind` | {'str': 7517} |
| `memAvailableKb` | {'int': 7517} |
| `memTotalKb` | {'int': 7517} |
| `otherPssKb` | {'int': 7517} |
| `processes` | {'int': 7517} |
| `pssFallbackProcesses` | {'int': 7517} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
