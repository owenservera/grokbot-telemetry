# sandbox_telemetry_parse — 2026-12-09 23:13:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3430573 lines=7596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7580 |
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
| `chromeBrowserPssKb` | {'int': 7580} |
| `chromeGpuPssKb` | {'int': 7580} |
| `chromeOtherPssKb` | {'int': 7580} |
| `chromeProcesses` | {'int': 7580} |
| `chromeProfiles` | {'int': 7580} |
| `chromeRendererMaxPssKb` | {'int': 7580} |
| `chromeRendererPssKb` | {'int': 7580} |
| `chromeRenderers` | {'int': 7580} |
| `chromeTabs` | {'int': 7580} |
| `chromeTabsProbedProfiles` | {'int': 7580} |
| `chromeUtilityPssKb` | {'int': 7580} |
| `desktopPssKb` | {'int': 7580} |
| `hostPssKb` | {'int': 7580} |
| `kind` | {'str': 7580} |
| `memAvailableKb` | {'int': 7580} |
| `memTotalKb` | {'int': 7580} |
| `otherPssKb` | {'int': 7580} |
| `processes` | {'int': 7580} |
| `pssFallbackProcesses` | {'int': 7580} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
