# sandbox_telemetry_parse — 2026-12-09 14:35:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3262877 lines=7224
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7210 |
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
| `chromeBrowserPssKb` | {'int': 7210} |
| `chromeGpuPssKb` | {'int': 7210} |
| `chromeOtherPssKb` | {'int': 7210} |
| `chromeProcesses` | {'int': 7210} |
| `chromeProfiles` | {'int': 7210} |
| `chromeRendererMaxPssKb` | {'int': 7210} |
| `chromeRendererPssKb` | {'int': 7210} |
| `chromeRenderers` | {'int': 7210} |
| `chromeTabs` | {'int': 7210} |
| `chromeTabsProbedProfiles` | {'int': 7210} |
| `chromeUtilityPssKb` | {'int': 7210} |
| `desktopPssKb` | {'int': 7210} |
| `hostPssKb` | {'int': 7210} |
| `kind` | {'str': 7210} |
| `memAvailableKb` | {'int': 7210} |
| `memTotalKb` | {'int': 7210} |
| `otherPssKb` | {'int': 7210} |
| `processes` | {'int': 7210} |
| `pssFallbackProcesses` | {'int': 7210} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
