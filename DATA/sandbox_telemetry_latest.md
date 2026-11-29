# sandbox_telemetry_parse — 2026-11-29 07:54:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1288815 lines=2855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2847 |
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
| `chromeBrowserPssKb` | {'int': 2847} |
| `chromeGpuPssKb` | {'int': 2847} |
| `chromeOtherPssKb` | {'int': 2847} |
| `chromeProcesses` | {'int': 2847} |
| `chromeProfiles` | {'int': 2847} |
| `chromeRendererMaxPssKb` | {'int': 2847} |
| `chromeRendererPssKb` | {'int': 2847} |
| `chromeRenderers` | {'int': 2847} |
| `chromeTabs` | {'int': 2847} |
| `chromeTabsProbedProfiles` | {'int': 2847} |
| `chromeUtilityPssKb` | {'int': 2847} |
| `desktopPssKb` | {'int': 2847} |
| `hostPssKb` | {'int': 2847} |
| `kind` | {'str': 2847} |
| `memAvailableKb` | {'int': 2847} |
| `memTotalKb` | {'int': 2847} |
| `otherPssKb` | {'int': 2847} |
| `processes` | {'int': 2847} |
| `pssFallbackProcesses` | {'int': 2847} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
