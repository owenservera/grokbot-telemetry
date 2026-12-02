# sandbox_telemetry_parse — 2026-12-02 05:39:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2633809 lines=5830
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5820 |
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
| `chromeBrowserPssKb` | {'int': 5820} |
| `chromeGpuPssKb` | {'int': 5820} |
| `chromeOtherPssKb` | {'int': 5820} |
| `chromeProcesses` | {'int': 5820} |
| `chromeProfiles` | {'int': 5820} |
| `chromeRendererMaxPssKb` | {'int': 5820} |
| `chromeRendererPssKb` | {'int': 5820} |
| `chromeRenderers` | {'int': 5820} |
| `chromeTabs` | {'int': 5820} |
| `chromeTabsProbedProfiles` | {'int': 5820} |
| `chromeUtilityPssKb` | {'int': 5820} |
| `desktopPssKb` | {'int': 5820} |
| `hostPssKb` | {'int': 5820} |
| `kind` | {'str': 5820} |
| `memAvailableKb` | {'int': 5820} |
| `memTotalKb` | {'int': 5820} |
| `otherPssKb` | {'int': 5820} |
| `processes` | {'int': 5820} |
| `pssFallbackProcesses` | {'int': 5820} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
