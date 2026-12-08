# sandbox_telemetry_parse — 2026-12-09 00:00:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2975737 lines=6589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6575 |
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
| `chromeBrowserPssKb` | {'int': 6575} |
| `chromeGpuPssKb` | {'int': 6575} |
| `chromeOtherPssKb` | {'int': 6575} |
| `chromeProcesses` | {'int': 6575} |
| `chromeProfiles` | {'int': 6575} |
| `chromeRendererMaxPssKb` | {'int': 6575} |
| `chromeRendererPssKb` | {'int': 6575} |
| `chromeRenderers` | {'int': 6575} |
| `chromeTabs` | {'int': 6575} |
| `chromeTabsProbedProfiles` | {'int': 6575} |
| `chromeUtilityPssKb` | {'int': 6575} |
| `desktopPssKb` | {'int': 6575} |
| `hostPssKb` | {'int': 6575} |
| `kind` | {'str': 6575} |
| `memAvailableKb` | {'int': 6575} |
| `memTotalKb` | {'int': 6575} |
| `otherPssKb` | {'int': 6575} |
| `processes` | {'int': 6575} |
| `pssFallbackProcesses` | {'int': 6575} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
