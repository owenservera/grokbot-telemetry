# sandbox_telemetry_parse — 2026-11-30 03:23:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1680700 lines=3721
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3713 |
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
| `chromeBrowserPssKb` | {'int': 3713} |
| `chromeGpuPssKb` | {'int': 3713} |
| `chromeOtherPssKb` | {'int': 3713} |
| `chromeProcesses` | {'int': 3713} |
| `chromeProfiles` | {'int': 3713} |
| `chromeRendererMaxPssKb` | {'int': 3713} |
| `chromeRendererPssKb` | {'int': 3713} |
| `chromeRenderers` | {'int': 3713} |
| `chromeTabs` | {'int': 3713} |
| `chromeTabsProbedProfiles` | {'int': 3713} |
| `chromeUtilityPssKb` | {'int': 3713} |
| `desktopPssKb` | {'int': 3713} |
| `hostPssKb` | {'int': 3713} |
| `kind` | {'str': 3713} |
| `memAvailableKb` | {'int': 3713} |
| `memTotalKb` | {'int': 3713} |
| `otherPssKb` | {'int': 3713} |
| `processes` | {'int': 3713} |
| `pssFallbackProcesses` | {'int': 3713} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
