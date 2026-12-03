# sandbox_telemetry_parse — 2026-12-03 15:28:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=477944 lines=1065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1055 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1055} |
| `chromeGpuPssKb` | {'int': 1055} |
| `chromeOtherPssKb` | {'int': 1055} |
| `chromeProcesses` | {'int': 1055} |
| `chromeProfiles` | {'int': 1055} |
| `chromeRendererMaxPssKb` | {'int': 1055} |
| `chromeRendererPssKb` | {'int': 1055} |
| `chromeRenderers` | {'int': 1055} |
| `chromeTabs` | {'int': 1055} |
| `chromeTabsProbedProfiles` | {'int': 1055} |
| `chromeUtilityPssKb` | {'int': 1055} |
| `desktopPssKb` | {'int': 1055} |
| `hostPssKb` | {'int': 1055} |
| `kind` | {'str': 1055} |
| `memAvailableKb` | {'int': 1055} |
| `memTotalKb` | {'int': 1055} |
| `otherPssKb` | {'int': 1055} |
| `processes` | {'int': 1055} |
| `pssFallbackProcesses` | {'int': 1055} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
