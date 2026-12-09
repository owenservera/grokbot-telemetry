# sandbox_telemetry_parse — 2026-12-09 14:21:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3259261 lines=7216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7202 |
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
| `chromeBrowserPssKb` | {'int': 7202} |
| `chromeGpuPssKb` | {'int': 7202} |
| `chromeOtherPssKb` | {'int': 7202} |
| `chromeProcesses` | {'int': 7202} |
| `chromeProfiles` | {'int': 7202} |
| `chromeRendererMaxPssKb` | {'int': 7202} |
| `chromeRendererPssKb` | {'int': 7202} |
| `chromeRenderers` | {'int': 7202} |
| `chromeTabs` | {'int': 7202} |
| `chromeTabsProbedProfiles` | {'int': 7202} |
| `chromeUtilityPssKb` | {'int': 7202} |
| `desktopPssKb` | {'int': 7202} |
| `hostPssKb` | {'int': 7202} |
| `kind` | {'str': 7202} |
| `memAvailableKb` | {'int': 7202} |
| `memTotalKb` | {'int': 7202} |
| `otherPssKb` | {'int': 7202} |
| `processes` | {'int': 7202} |
| `pssFallbackProcesses` | {'int': 7202} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
