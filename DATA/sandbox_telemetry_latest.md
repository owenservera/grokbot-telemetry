# sandbox_telemetry_parse — 2026-12-04 10:50:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=848070 lines=1885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1873 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 1873} |
| `chromeGpuPssKb` | {'int': 1873} |
| `chromeOtherPssKb` | {'int': 1873} |
| `chromeProcesses` | {'int': 1873} |
| `chromeProfiles` | {'int': 1873} |
| `chromeRendererMaxPssKb` | {'int': 1873} |
| `chromeRendererPssKb` | {'int': 1873} |
| `chromeRenderers` | {'int': 1873} |
| `chromeTabs` | {'int': 1873} |
| `chromeTabsProbedProfiles` | {'int': 1873} |
| `chromeUtilityPssKb` | {'int': 1873} |
| `desktopPssKb` | {'int': 1873} |
| `hostPssKb` | {'int': 1873} |
| `kind` | {'str': 1873} |
| `memAvailableKb` | {'int': 1873} |
| `memTotalKb` | {'int': 1873} |
| `otherPssKb` | {'int': 1873} |
| `processes` | {'int': 1873} |
| `pssFallbackProcesses` | {'int': 1873} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
