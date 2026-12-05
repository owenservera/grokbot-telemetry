# sandbox_telemetry_parse — 2026-12-05 14:56:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1364034 lines=3026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3014 |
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
| `chromeBrowserPssKb` | {'int': 3014} |
| `chromeGpuPssKb` | {'int': 3014} |
| `chromeOtherPssKb` | {'int': 3014} |
| `chromeProcesses` | {'int': 3014} |
| `chromeProfiles` | {'int': 3014} |
| `chromeRendererMaxPssKb` | {'int': 3014} |
| `chromeRendererPssKb` | {'int': 3014} |
| `chromeRenderers` | {'int': 3014} |
| `chromeTabs` | {'int': 3014} |
| `chromeTabsProbedProfiles` | {'int': 3014} |
| `chromeUtilityPssKb` | {'int': 3014} |
| `desktopPssKb` | {'int': 3014} |
| `hostPssKb` | {'int': 3014} |
| `kind` | {'str': 3014} |
| `memAvailableKb` | {'int': 3014} |
| `memTotalKb` | {'int': 3014} |
| `otherPssKb` | {'int': 3014} |
| `processes` | {'int': 3014} |
| `pssFallbackProcesses` | {'int': 3014} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
