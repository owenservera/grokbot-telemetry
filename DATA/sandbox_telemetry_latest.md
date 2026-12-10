# sandbox_telemetry_parse — 2026-12-10 11:32:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3687604 lines=8164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8148 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8148} |
| `chromeGpuPssKb` | {'int': 8148} |
| `chromeOtherPssKb` | {'int': 8148} |
| `chromeProcesses` | {'int': 8148} |
| `chromeProfiles` | {'int': 8148} |
| `chromeRendererMaxPssKb` | {'int': 8148} |
| `chromeRendererPssKb` | {'int': 8148} |
| `chromeRenderers` | {'int': 8148} |
| `chromeTabs` | {'int': 8148} |
| `chromeTabsProbedProfiles` | {'int': 8148} |
| `chromeUtilityPssKb` | {'int': 8148} |
| `desktopPssKb` | {'int': 8148} |
| `hostPssKb` | {'int': 8148} |
| `kind` | {'str': 8148} |
| `memAvailableKb` | {'int': 8148} |
| `memTotalKb` | {'int': 8148} |
| `otherPssKb` | {'int': 8148} |
| `processes` | {'int': 8148} |
| `pssFallbackProcesses` | {'int': 8148} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
