# sandbox_telemetry_parse — 2026-12-06 16:13:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1836666 lines=4071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4059 |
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
| `chromeBrowserPssKb` | {'int': 4059} |
| `chromeGpuPssKb` | {'int': 4059} |
| `chromeOtherPssKb` | {'int': 4059} |
| `chromeProcesses` | {'int': 4059} |
| `chromeProfiles` | {'int': 4059} |
| `chromeRendererMaxPssKb` | {'int': 4059} |
| `chromeRendererPssKb` | {'int': 4059} |
| `chromeRenderers` | {'int': 4059} |
| `chromeTabs` | {'int': 4059} |
| `chromeTabsProbedProfiles` | {'int': 4059} |
| `chromeUtilityPssKb` | {'int': 4059} |
| `desktopPssKb` | {'int': 4059} |
| `hostPssKb` | {'int': 4059} |
| `kind` | {'str': 4059} |
| `memAvailableKb` | {'int': 4059} |
| `memTotalKb` | {'int': 4059} |
| `otherPssKb` | {'int': 4059} |
| `processes` | {'int': 4059} |
| `pssFallbackProcesses` | {'int': 4059} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
