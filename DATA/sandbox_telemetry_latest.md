# sandbox_telemetry_parse — 2026-11-30 13:18:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1869791 lines=4139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4131 |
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
| `chromeBrowserPssKb` | {'int': 4131} |
| `chromeGpuPssKb` | {'int': 4131} |
| `chromeOtherPssKb` | {'int': 4131} |
| `chromeProcesses` | {'int': 4131} |
| `chromeProfiles` | {'int': 4131} |
| `chromeRendererMaxPssKb` | {'int': 4131} |
| `chromeRendererPssKb` | {'int': 4131} |
| `chromeRenderers` | {'int': 4131} |
| `chromeTabs` | {'int': 4131} |
| `chromeTabsProbedProfiles` | {'int': 4131} |
| `chromeUtilityPssKb` | {'int': 4131} |
| `desktopPssKb` | {'int': 4131} |
| `hostPssKb` | {'int': 4131} |
| `kind` | {'str': 4131} |
| `memAvailableKb` | {'int': 4131} |
| `memTotalKb` | {'int': 4131} |
| `otherPssKb` | {'int': 4131} |
| `processes` | {'int': 4131} |
| `pssFallbackProcesses` | {'int': 4131} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
