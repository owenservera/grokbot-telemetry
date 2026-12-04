# sandbox_telemetry_parse — 2026-12-04 14:55:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=930380 lines=2067
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2055 |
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
| `chromeBrowserPssKb` | {'int': 2055} |
| `chromeGpuPssKb` | {'int': 2055} |
| `chromeOtherPssKb` | {'int': 2055} |
| `chromeProcesses` | {'int': 2055} |
| `chromeProfiles` | {'int': 2055} |
| `chromeRendererMaxPssKb` | {'int': 2055} |
| `chromeRendererPssKb` | {'int': 2055} |
| `chromeRenderers` | {'int': 2055} |
| `chromeTabs` | {'int': 2055} |
| `chromeTabsProbedProfiles` | {'int': 2055} |
| `chromeUtilityPssKb` | {'int': 2055} |
| `desktopPssKb` | {'int': 2055} |
| `hostPssKb` | {'int': 2055} |
| `kind` | {'str': 2055} |
| `memAvailableKb` | {'int': 2055} |
| `memTotalKb` | {'int': 2055} |
| `otherPssKb` | {'int': 2055} |
| `processes` | {'int': 2055} |
| `pssFallbackProcesses` | {'int': 2055} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
