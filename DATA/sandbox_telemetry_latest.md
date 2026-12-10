# sandbox_telemetry_parse — 2026-12-10 22:59:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3920543 lines=8680
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8662 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8662} |
| `chromeGpuPssKb` | {'int': 8662} |
| `chromeOtherPssKb` | {'int': 8662} |
| `chromeProcesses` | {'int': 8662} |
| `chromeProfiles` | {'int': 8662} |
| `chromeRendererMaxPssKb` | {'int': 8662} |
| `chromeRendererPssKb` | {'int': 8662} |
| `chromeRenderers` | {'int': 8662} |
| `chromeTabs` | {'int': 8662} |
| `chromeTabsProbedProfiles` | {'int': 8662} |
| `chromeUtilityPssKb` | {'int': 8662} |
| `desktopPssKb` | {'int': 8662} |
| `hostPssKb` | {'int': 8662} |
| `kind` | {'str': 8662} |
| `memAvailableKb` | {'int': 8662} |
| `memTotalKb` | {'int': 8662} |
| `otherPssKb` | {'int': 8662} |
| `processes` | {'int': 8662} |
| `pssFallbackProcesses` | {'int': 8662} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
