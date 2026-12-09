# sandbox_telemetry_parse — 2026-12-09 10:03:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3171064 lines=7021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7007 |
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
| `chromeBrowserPssKb` | {'int': 7007} |
| `chromeGpuPssKb` | {'int': 7007} |
| `chromeOtherPssKb` | {'int': 7007} |
| `chromeProcesses` | {'int': 7007} |
| `chromeProfiles` | {'int': 7007} |
| `chromeRendererMaxPssKb` | {'int': 7007} |
| `chromeRendererPssKb` | {'int': 7007} |
| `chromeRenderers` | {'int': 7007} |
| `chromeTabs` | {'int': 7007} |
| `chromeTabsProbedProfiles` | {'int': 7007} |
| `chromeUtilityPssKb` | {'int': 7007} |
| `desktopPssKb` | {'int': 7007} |
| `hostPssKb` | {'int': 7007} |
| `kind` | {'str': 7007} |
| `memAvailableKb` | {'int': 7007} |
| `memTotalKb` | {'int': 7007} |
| `otherPssKb` | {'int': 7007} |
| `processes` | {'int': 7007} |
| `pssFallbackProcesses` | {'int': 7007} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
