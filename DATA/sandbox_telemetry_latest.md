# sandbox_telemetry_parse — 2026-11-29 08:51:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1310528 lines=2903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2895 |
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
| `chromeBrowserPssKb` | {'int': 2895} |
| `chromeGpuPssKb` | {'int': 2895} |
| `chromeOtherPssKb` | {'int': 2895} |
| `chromeProcesses` | {'int': 2895} |
| `chromeProfiles` | {'int': 2895} |
| `chromeRendererMaxPssKb` | {'int': 2895} |
| `chromeRendererPssKb` | {'int': 2895} |
| `chromeRenderers` | {'int': 2895} |
| `chromeTabs` | {'int': 2895} |
| `chromeTabsProbedProfiles` | {'int': 2895} |
| `chromeUtilityPssKb` | {'int': 2895} |
| `desktopPssKb` | {'int': 2895} |
| `hostPssKb` | {'int': 2895} |
| `kind` | {'str': 2895} |
| `memAvailableKb` | {'int': 2895} |
| `memTotalKb` | {'int': 2895} |
| `otherPssKb` | {'int': 2895} |
| `processes` | {'int': 2895} |
| `pssFallbackProcesses` | {'int': 2895} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
