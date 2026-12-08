# sandbox_telemetry_parse — 2026-12-08 13:18:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2768350 lines=6129
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6117 |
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
| `chromeBrowserPssKb` | {'int': 6117} |
| `chromeGpuPssKb` | {'int': 6117} |
| `chromeOtherPssKb` | {'int': 6117} |
| `chromeProcesses` | {'int': 6117} |
| `chromeProfiles` | {'int': 6117} |
| `chromeRendererMaxPssKb` | {'int': 6117} |
| `chromeRendererPssKb` | {'int': 6117} |
| `chromeRenderers` | {'int': 6117} |
| `chromeTabs` | {'int': 6117} |
| `chromeTabsProbedProfiles` | {'int': 6117} |
| `chromeUtilityPssKb` | {'int': 6117} |
| `desktopPssKb` | {'int': 6117} |
| `hostPssKb` | {'int': 6117} |
| `kind` | {'str': 6117} |
| `memAvailableKb` | {'int': 6117} |
| `memTotalKb` | {'int': 6117} |
| `otherPssKb` | {'int': 6117} |
| `processes` | {'int': 6117} |
| `pssFallbackProcesses` | {'int': 6117} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
