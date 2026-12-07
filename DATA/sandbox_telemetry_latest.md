# sandbox_telemetry_parse — 2026-12-07 18:14:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2372282 lines=5254
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5242 |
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
| `chromeBrowserPssKb` | {'int': 5242} |
| `chromeGpuPssKb` | {'int': 5242} |
| `chromeOtherPssKb` | {'int': 5242} |
| `chromeProcesses` | {'int': 5242} |
| `chromeProfiles` | {'int': 5242} |
| `chromeRendererMaxPssKb` | {'int': 5242} |
| `chromeRendererPssKb` | {'int': 5242} |
| `chromeRenderers` | {'int': 5242} |
| `chromeTabs` | {'int': 5242} |
| `chromeTabsProbedProfiles` | {'int': 5242} |
| `chromeUtilityPssKb` | {'int': 5242} |
| `desktopPssKb` | {'int': 5242} |
| `hostPssKb` | {'int': 5242} |
| `kind` | {'str': 5242} |
| `memAvailableKb` | {'int': 5242} |
| `memTotalKb` | {'int': 5242} |
| `otherPssKb` | {'int': 5242} |
| `processes` | {'int': 5242} |
| `pssFallbackProcesses` | {'int': 5242} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
