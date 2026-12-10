# sandbox_telemetry_parse — 2026-12-10 06:45:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3589775 lines=7948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7932 |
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
| `chromeBrowserPssKb` | {'int': 7932} |
| `chromeGpuPssKb` | {'int': 7932} |
| `chromeOtherPssKb` | {'int': 7932} |
| `chromeProcesses` | {'int': 7932} |
| `chromeProfiles` | {'int': 7932} |
| `chromeRendererMaxPssKb` | {'int': 7932} |
| `chromeRendererPssKb` | {'int': 7932} |
| `chromeRenderers` | {'int': 7932} |
| `chromeTabs` | {'int': 7932} |
| `chromeTabsProbedProfiles` | {'int': 7932} |
| `chromeUtilityPssKb` | {'int': 7932} |
| `desktopPssKb` | {'int': 7932} |
| `hostPssKb` | {'int': 7932} |
| `kind` | {'str': 7932} |
| `memAvailableKb` | {'int': 7932} |
| `memTotalKb` | {'int': 7932} |
| `otherPssKb` | {'int': 7932} |
| `processes` | {'int': 7932} |
| `pssFallbackProcesses` | {'int': 7932} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
