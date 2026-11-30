# sandbox_telemetry_parse — 2026-11-30 13:27:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1873415 lines=4147
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4139 |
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
| `chromeBrowserPssKb` | {'int': 4139} |
| `chromeGpuPssKb` | {'int': 4139} |
| `chromeOtherPssKb` | {'int': 4139} |
| `chromeProcesses` | {'int': 4139} |
| `chromeProfiles` | {'int': 4139} |
| `chromeRendererMaxPssKb` | {'int': 4139} |
| `chromeRendererPssKb` | {'int': 4139} |
| `chromeRenderers` | {'int': 4139} |
| `chromeTabs` | {'int': 4139} |
| `chromeTabsProbedProfiles` | {'int': 4139} |
| `chromeUtilityPssKb` | {'int': 4139} |
| `desktopPssKb` | {'int': 4139} |
| `hostPssKb` | {'int': 4139} |
| `kind` | {'str': 4139} |
| `memAvailableKb` | {'int': 4139} |
| `memTotalKb` | {'int': 4139} |
| `otherPssKb` | {'int': 4139} |
| `processes` | {'int': 4139} |
| `pssFallbackProcesses` | {'int': 4139} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
