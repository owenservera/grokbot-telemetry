# sandbox_telemetry_parse — 2026-12-09 05:21:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3081541 lines=6823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6809 |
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
| `chromeBrowserPssKb` | {'int': 6809} |
| `chromeGpuPssKb` | {'int': 6809} |
| `chromeOtherPssKb` | {'int': 6809} |
| `chromeProcesses` | {'int': 6809} |
| `chromeProfiles` | {'int': 6809} |
| `chromeRendererMaxPssKb` | {'int': 6809} |
| `chromeRendererPssKb` | {'int': 6809} |
| `chromeRenderers` | {'int': 6809} |
| `chromeTabs` | {'int': 6809} |
| `chromeTabsProbedProfiles` | {'int': 6809} |
| `chromeUtilityPssKb` | {'int': 6809} |
| `desktopPssKb` | {'int': 6809} |
| `hostPssKb` | {'int': 6809} |
| `kind` | {'str': 6809} |
| `memAvailableKb` | {'int': 6809} |
| `memTotalKb` | {'int': 6809} |
| `otherPssKb` | {'int': 6809} |
| `processes` | {'int': 6809} |
| `pssFallbackProcesses` | {'int': 6809} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
