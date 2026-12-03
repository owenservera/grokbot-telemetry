# sandbox_telemetry_parse — 2026-12-03 15:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=467994 lines=1043
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1033 |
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
| `chromeBrowserPssKb` | {'int': 1033} |
| `chromeGpuPssKb` | {'int': 1033} |
| `chromeOtherPssKb` | {'int': 1033} |
| `chromeProcesses` | {'int': 1033} |
| `chromeProfiles` | {'int': 1033} |
| `chromeRendererMaxPssKb` | {'int': 1033} |
| `chromeRendererPssKb` | {'int': 1033} |
| `chromeRenderers` | {'int': 1033} |
| `chromeTabs` | {'int': 1033} |
| `chromeTabsProbedProfiles` | {'int': 1033} |
| `chromeUtilityPssKb` | {'int': 1033} |
| `desktopPssKb` | {'int': 1033} |
| `hostPssKb` | {'int': 1033} |
| `kind` | {'str': 1033} |
| `memAvailableKb` | {'int': 1033} |
| `memTotalKb` | {'int': 1033} |
| `otherPssKb` | {'int': 1033} |
| `processes` | {'int': 1033} |
| `pssFallbackProcesses` | {'int': 1033} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
