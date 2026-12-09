# sandbox_telemetry_parse — 2026-12-09 23:35:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3437808 lines=7612
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7596 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7596} |
| `chromeGpuPssKb` | {'int': 7596} |
| `chromeOtherPssKb` | {'int': 7596} |
| `chromeProcesses` | {'int': 7596} |
| `chromeProfiles` | {'int': 7596} |
| `chromeRendererMaxPssKb` | {'int': 7596} |
| `chromeRendererPssKb` | {'int': 7596} |
| `chromeRenderers` | {'int': 7596} |
| `chromeTabs` | {'int': 7596} |
| `chromeTabsProbedProfiles` | {'int': 7596} |
| `chromeUtilityPssKb` | {'int': 7596} |
| `desktopPssKb` | {'int': 7596} |
| `hostPssKb` | {'int': 7596} |
| `kind` | {'str': 7596} |
| `memAvailableKb` | {'int': 7596} |
| `memTotalKb` | {'int': 7596} |
| `otherPssKb` | {'int': 7596} |
| `processes` | {'int': 7596} |
| `pssFallbackProcesses` | {'int': 7596} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
