# sandbox_telemetry_parse — 2026-11-30 05:30:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1720950 lines=3810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3802 |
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
| `chromeBrowserPssKb` | {'int': 3802} |
| `chromeGpuPssKb` | {'int': 3802} |
| `chromeOtherPssKb` | {'int': 3802} |
| `chromeProcesses` | {'int': 3802} |
| `chromeProfiles` | {'int': 3802} |
| `chromeRendererMaxPssKb` | {'int': 3802} |
| `chromeRendererPssKb` | {'int': 3802} |
| `chromeRenderers` | {'int': 3802} |
| `chromeTabs` | {'int': 3802} |
| `chromeTabsProbedProfiles` | {'int': 3802} |
| `chromeUtilityPssKb` | {'int': 3802} |
| `desktopPssKb` | {'int': 3802} |
| `hostPssKb` | {'int': 3802} |
| `kind` | {'str': 3802} |
| `memAvailableKb` | {'int': 3802} |
| `memTotalKb` | {'int': 3802} |
| `otherPssKb` | {'int': 3802} |
| `processes` | {'int': 3802} |
| `pssFallbackProcesses` | {'int': 3802} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
