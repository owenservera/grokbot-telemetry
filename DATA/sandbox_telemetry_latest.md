# sandbox_telemetry_parse — 2026-12-09 05:24:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3082897 lines=6826
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6812 |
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
| `chromeBrowserPssKb` | {'int': 6812} |
| `chromeGpuPssKb` | {'int': 6812} |
| `chromeOtherPssKb` | {'int': 6812} |
| `chromeProcesses` | {'int': 6812} |
| `chromeProfiles` | {'int': 6812} |
| `chromeRendererMaxPssKb` | {'int': 6812} |
| `chromeRendererPssKb` | {'int': 6812} |
| `chromeRenderers` | {'int': 6812} |
| `chromeTabs` | {'int': 6812} |
| `chromeTabsProbedProfiles` | {'int': 6812} |
| `chromeUtilityPssKb` | {'int': 6812} |
| `desktopPssKb` | {'int': 6812} |
| `hostPssKb` | {'int': 6812} |
| `kind` | {'str': 6812} |
| `memAvailableKb` | {'int': 6812} |
| `memTotalKb` | {'int': 6812} |
| `otherPssKb` | {'int': 6812} |
| `processes` | {'int': 6812} |
| `pssFallbackProcesses` | {'int': 6812} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
