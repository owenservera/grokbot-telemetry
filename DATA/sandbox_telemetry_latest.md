# sandbox_telemetry_parse — 2026-12-10 18:13:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3820903 lines=8460
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8442 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8442} |
| `chromeGpuPssKb` | {'int': 8442} |
| `chromeOtherPssKb` | {'int': 8442} |
| `chromeProcesses` | {'int': 8442} |
| `chromeProfiles` | {'int': 8442} |
| `chromeRendererMaxPssKb` | {'int': 8442} |
| `chromeRendererPssKb` | {'int': 8442} |
| `chromeRenderers` | {'int': 8442} |
| `chromeTabs` | {'int': 8442} |
| `chromeTabsProbedProfiles` | {'int': 8442} |
| `chromeUtilityPssKb` | {'int': 8442} |
| `desktopPssKb` | {'int': 8442} |
| `hostPssKb` | {'int': 8442} |
| `kind` | {'str': 8442} |
| `memAvailableKb` | {'int': 8442} |
| `memTotalKb` | {'int': 8442} |
| `otherPssKb` | {'int': 8442} |
| `processes` | {'int': 8442} |
| `pssFallbackProcesses` | {'int': 8442} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
