# sandbox_telemetry_parse — 2026-12-06 10:09:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1719941 lines=3813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3801 |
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
| `chromeBrowserPssKb` | {'int': 3801} |
| `chromeGpuPssKb` | {'int': 3801} |
| `chromeOtherPssKb` | {'int': 3801} |
| `chromeProcesses` | {'int': 3801} |
| `chromeProfiles` | {'int': 3801} |
| `chromeRendererMaxPssKb` | {'int': 3801} |
| `chromeRendererPssKb` | {'int': 3801} |
| `chromeRenderers` | {'int': 3801} |
| `chromeTabs` | {'int': 3801} |
| `chromeTabsProbedProfiles` | {'int': 3801} |
| `chromeUtilityPssKb` | {'int': 3801} |
| `desktopPssKb` | {'int': 3801} |
| `hostPssKb` | {'int': 3801} |
| `kind` | {'str': 3801} |
| `memAvailableKb` | {'int': 3801} |
| `memTotalKb` | {'int': 3801} |
| `otherPssKb` | {'int': 3801} |
| `processes` | {'int': 3801} |
| `pssFallbackProcesses` | {'int': 3801} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
