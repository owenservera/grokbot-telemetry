# sandbox_telemetry_parse — 2026-12-03 03:40:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=252758 lines=567
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 557 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 557} |
| `chromeGpuPssKb` | {'int': 557} |
| `chromeOtherPssKb` | {'int': 557} |
| `chromeProcesses` | {'int': 557} |
| `chromeProfiles` | {'int': 557} |
| `chromeRendererMaxPssKb` | {'int': 557} |
| `chromeRendererPssKb` | {'int': 557} |
| `chromeRenderers` | {'int': 557} |
| `chromeTabs` | {'int': 557} |
| `chromeTabsProbedProfiles` | {'int': 557} |
| `chromeUtilityPssKb` | {'int': 557} |
| `desktopPssKb` | {'int': 557} |
| `hostPssKb` | {'int': 557} |
| `kind` | {'str': 557} |
| `memAvailableKb` | {'int': 557} |
| `memTotalKb` | {'int': 557} |
| `otherPssKb` | {'int': 557} |
| `processes` | {'int': 557} |
| `pssFallbackProcesses` | {'int': 557} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
