# sandbox_telemetry_parse — 2026-11-29 11:15:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1362554 lines=3018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3010 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3010} |
| `chromeGpuPssKb` | {'int': 3010} |
| `chromeOtherPssKb` | {'int': 3010} |
| `chromeProcesses` | {'int': 3010} |
| `chromeProfiles` | {'int': 3010} |
| `chromeRendererMaxPssKb` | {'int': 3010} |
| `chromeRendererPssKb` | {'int': 3010} |
| `chromeRenderers` | {'int': 3010} |
| `chromeTabs` | {'int': 3010} |
| `chromeTabsProbedProfiles` | {'int': 3010} |
| `chromeUtilityPssKb` | {'int': 3010} |
| `desktopPssKb` | {'int': 3010} |
| `hostPssKb` | {'int': 3010} |
| `kind` | {'str': 3010} |
| `memAvailableKb` | {'int': 3010} |
| `memTotalKb` | {'int': 3010} |
| `otherPssKb` | {'int': 3010} |
| `processes` | {'int': 3010} |
| `pssFallbackProcesses` | {'int': 3010} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
