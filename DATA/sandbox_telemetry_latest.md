# sandbox_telemetry_parse — 2026-12-09 02:59:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3035413 lines=6721
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6707 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6707} |
| `chromeGpuPssKb` | {'int': 6707} |
| `chromeOtherPssKb` | {'int': 6707} |
| `chromeProcesses` | {'int': 6707} |
| `chromeProfiles` | {'int': 6707} |
| `chromeRendererMaxPssKb` | {'int': 6707} |
| `chromeRendererPssKb` | {'int': 6707} |
| `chromeRenderers` | {'int': 6707} |
| `chromeTabs` | {'int': 6707} |
| `chromeTabsProbedProfiles` | {'int': 6707} |
| `chromeUtilityPssKb` | {'int': 6707} |
| `desktopPssKb` | {'int': 6707} |
| `hostPssKb` | {'int': 6707} |
| `kind` | {'str': 6707} |
| `memAvailableKb` | {'int': 6707} |
| `memTotalKb` | {'int': 6707} |
| `otherPssKb` | {'int': 6707} |
| `processes` | {'int': 6707} |
| `pssFallbackProcesses` | {'int': 6707} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
