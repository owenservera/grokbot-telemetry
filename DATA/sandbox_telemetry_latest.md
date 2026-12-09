# sandbox_telemetry_parse — 2026-12-09 08:30:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3141674 lines=6956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6942 |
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
| `chromeBrowserPssKb` | {'int': 6942} |
| `chromeGpuPssKb` | {'int': 6942} |
| `chromeOtherPssKb` | {'int': 6942} |
| `chromeProcesses` | {'int': 6942} |
| `chromeProfiles` | {'int': 6942} |
| `chromeRendererMaxPssKb` | {'int': 6942} |
| `chromeRendererPssKb` | {'int': 6942} |
| `chromeRenderers` | {'int': 6942} |
| `chromeTabs` | {'int': 6942} |
| `chromeTabsProbedProfiles` | {'int': 6942} |
| `chromeUtilityPssKb` | {'int': 6942} |
| `desktopPssKb` | {'int': 6942} |
| `hostPssKb` | {'int': 6942} |
| `kind` | {'str': 6942} |
| `memAvailableKb` | {'int': 6942} |
| `memTotalKb` | {'int': 6942} |
| `otherPssKb` | {'int': 6942} |
| `processes` | {'int': 6942} |
| `pssFallbackProcesses` | {'int': 6942} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
