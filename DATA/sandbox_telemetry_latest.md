# sandbox_telemetry_parse — 2026-12-05 15:55:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1382567 lines=3067
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3055 |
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
| `chromeBrowserPssKb` | {'int': 3055} |
| `chromeGpuPssKb` | {'int': 3055} |
| `chromeOtherPssKb` | {'int': 3055} |
| `chromeProcesses` | {'int': 3055} |
| `chromeProfiles` | {'int': 3055} |
| `chromeRendererMaxPssKb` | {'int': 3055} |
| `chromeRendererPssKb` | {'int': 3055} |
| `chromeRenderers` | {'int': 3055} |
| `chromeTabs` | {'int': 3055} |
| `chromeTabsProbedProfiles` | {'int': 3055} |
| `chromeUtilityPssKb` | {'int': 3055} |
| `desktopPssKb` | {'int': 3055} |
| `hostPssKb` | {'int': 3055} |
| `kind` | {'str': 3055} |
| `memAvailableKb` | {'int': 3055} |
| `memTotalKb` | {'int': 3055} |
| `otherPssKb` | {'int': 3055} |
| `processes` | {'int': 3055} |
| `pssFallbackProcesses` | {'int': 3055} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
