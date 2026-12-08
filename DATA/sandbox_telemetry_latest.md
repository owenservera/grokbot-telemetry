# sandbox_telemetry_parse — 2026-12-08 23:47:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2970308 lines=6577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6563 |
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
| `chromeBrowserPssKb` | {'int': 6563} |
| `chromeGpuPssKb` | {'int': 6563} |
| `chromeOtherPssKb` | {'int': 6563} |
| `chromeProcesses` | {'int': 6563} |
| `chromeProfiles` | {'int': 6563} |
| `chromeRendererMaxPssKb` | {'int': 6563} |
| `chromeRendererPssKb` | {'int': 6563} |
| `chromeRenderers` | {'int': 6563} |
| `chromeTabs` | {'int': 6563} |
| `chromeTabsProbedProfiles` | {'int': 6563} |
| `chromeUtilityPssKb` | {'int': 6563} |
| `desktopPssKb` | {'int': 6563} |
| `hostPssKb` | {'int': 6563} |
| `kind` | {'str': 6563} |
| `memAvailableKb` | {'int': 6563} |
| `memTotalKb` | {'int': 6563} |
| `otherPssKb` | {'int': 6563} |
| `processes` | {'int': 6563} |
| `pssFallbackProcesses` | {'int': 6563} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
