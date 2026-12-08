# sandbox_telemetry_parse — 2026-12-08 17:37:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2851314 lines=6314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6300 |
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
| `chromeBrowserPssKb` | {'int': 6300} |
| `chromeGpuPssKb` | {'int': 6300} |
| `chromeOtherPssKb` | {'int': 6300} |
| `chromeProcesses` | {'int': 6300} |
| `chromeProfiles` | {'int': 6300} |
| `chromeRendererMaxPssKb` | {'int': 6300} |
| `chromeRendererPssKb` | {'int': 6300} |
| `chromeRenderers` | {'int': 6300} |
| `chromeTabs` | {'int': 6300} |
| `chromeTabsProbedProfiles` | {'int': 6300} |
| `chromeUtilityPssKb` | {'int': 6300} |
| `desktopPssKb` | {'int': 6300} |
| `hostPssKb` | {'int': 6300} |
| `kind` | {'str': 6300} |
| `memAvailableKb` | {'int': 6300} |
| `memTotalKb` | {'int': 6300} |
| `otherPssKb` | {'int': 6300} |
| `processes` | {'int': 6300} |
| `pssFallbackProcesses` | {'int': 6300} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
