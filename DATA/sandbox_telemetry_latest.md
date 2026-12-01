# sandbox_telemetry_parse — 2026-12-01 21:43:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2481886 lines=5494
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5484 |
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
| `chromeBrowserPssKb` | {'int': 5484} |
| `chromeGpuPssKb` | {'int': 5484} |
| `chromeOtherPssKb` | {'int': 5484} |
| `chromeProcesses` | {'int': 5484} |
| `chromeProfiles` | {'int': 5484} |
| `chromeRendererMaxPssKb` | {'int': 5484} |
| `chromeRendererPssKb` | {'int': 5484} |
| `chromeRenderers` | {'int': 5484} |
| `chromeTabs` | {'int': 5484} |
| `chromeTabsProbedProfiles` | {'int': 5484} |
| `chromeUtilityPssKb` | {'int': 5484} |
| `desktopPssKb` | {'int': 5484} |
| `hostPssKb` | {'int': 5484} |
| `kind` | {'str': 5484} |
| `memAvailableKb` | {'int': 5484} |
| `memTotalKb` | {'int': 5484} |
| `otherPssKb` | {'int': 5484} |
| `processes` | {'int': 5484} |
| `pssFallbackProcesses` | {'int': 5484} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
