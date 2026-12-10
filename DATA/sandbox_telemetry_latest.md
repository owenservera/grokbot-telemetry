# sandbox_telemetry_parse — 2026-12-10 02:08:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3488454 lines=7724
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7708 |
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
| `chromeBrowserPssKb` | {'int': 7708} |
| `chromeGpuPssKb` | {'int': 7708} |
| `chromeOtherPssKb` | {'int': 7708} |
| `chromeProcesses` | {'int': 7708} |
| `chromeProfiles` | {'int': 7708} |
| `chromeRendererMaxPssKb` | {'int': 7708} |
| `chromeRendererPssKb` | {'int': 7708} |
| `chromeRenderers` | {'int': 7708} |
| `chromeTabs` | {'int': 7708} |
| `chromeTabsProbedProfiles` | {'int': 7708} |
| `chromeUtilityPssKb` | {'int': 7708} |
| `desktopPssKb` | {'int': 7708} |
| `hostPssKb` | {'int': 7708} |
| `kind` | {'str': 7708} |
| `memAvailableKb` | {'int': 7708} |
| `memTotalKb` | {'int': 7708} |
| `otherPssKb` | {'int': 7708} |
| `processes` | {'int': 7708} |
| `pssFallbackProcesses` | {'int': 7708} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
