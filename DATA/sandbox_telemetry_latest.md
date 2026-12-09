# sandbox_telemetry_parse — 2026-12-09 05:10:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3077922 lines=6815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6801 |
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
| `chromeBrowserPssKb` | {'int': 6801} |
| `chromeGpuPssKb` | {'int': 6801} |
| `chromeOtherPssKb` | {'int': 6801} |
| `chromeProcesses` | {'int': 6801} |
| `chromeProfiles` | {'int': 6801} |
| `chromeRendererMaxPssKb` | {'int': 6801} |
| `chromeRendererPssKb` | {'int': 6801} |
| `chromeRenderers` | {'int': 6801} |
| `chromeTabs` | {'int': 6801} |
| `chromeTabsProbedProfiles` | {'int': 6801} |
| `chromeUtilityPssKb` | {'int': 6801} |
| `desktopPssKb` | {'int': 6801} |
| `hostPssKb` | {'int': 6801} |
| `kind` | {'str': 6801} |
| `memAvailableKb` | {'int': 6801} |
| `memTotalKb` | {'int': 6801} |
| `otherPssKb` | {'int': 6801} |
| `processes` | {'int': 6801} |
| `pssFallbackProcesses` | {'int': 6801} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
