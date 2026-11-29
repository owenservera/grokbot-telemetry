# sandbox_telemetry_parse — 2026-11-29 05:40:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1240406 lines=2748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2740 |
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
| `chromeBrowserPssKb` | {'int': 2740} |
| `chromeGpuPssKb` | {'int': 2740} |
| `chromeOtherPssKb` | {'int': 2740} |
| `chromeProcesses` | {'int': 2740} |
| `chromeProfiles` | {'int': 2740} |
| `chromeRendererMaxPssKb` | {'int': 2740} |
| `chromeRendererPssKb` | {'int': 2740} |
| `chromeRenderers` | {'int': 2740} |
| `chromeTabs` | {'int': 2740} |
| `chromeTabsProbedProfiles` | {'int': 2740} |
| `chromeUtilityPssKb` | {'int': 2740} |
| `desktopPssKb` | {'int': 2740} |
| `hostPssKb` | {'int': 2740} |
| `kind` | {'str': 2740} |
| `memAvailableKb` | {'int': 2740} |
| `memTotalKb` | {'int': 2740} |
| `otherPssKb` | {'int': 2740} |
| `processes` | {'int': 2740} |
| `pssFallbackProcesses` | {'int': 2740} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
