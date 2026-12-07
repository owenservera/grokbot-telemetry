# sandbox_telemetry_parse — 2026-12-07 12:36:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2256356 lines=4998
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4986 |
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
| `chromeBrowserPssKb` | {'int': 4986} |
| `chromeGpuPssKb` | {'int': 4986} |
| `chromeOtherPssKb` | {'int': 4986} |
| `chromeProcesses` | {'int': 4986} |
| `chromeProfiles` | {'int': 4986} |
| `chromeRendererMaxPssKb` | {'int': 4986} |
| `chromeRendererPssKb` | {'int': 4986} |
| `chromeRenderers` | {'int': 4986} |
| `chromeTabs` | {'int': 4986} |
| `chromeTabsProbedProfiles` | {'int': 4986} |
| `chromeUtilityPssKb` | {'int': 4986} |
| `desktopPssKb` | {'int': 4986} |
| `hostPssKb` | {'int': 4986} |
| `kind` | {'str': 4986} |
| `memAvailableKb` | {'int': 4986} |
| `memTotalKb` | {'int': 4986} |
| `otherPssKb` | {'int': 4986} |
| `processes` | {'int': 4986} |
| `pssFallbackProcesses` | {'int': 4986} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
