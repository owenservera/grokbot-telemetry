# sandbox_telemetry_parse — 2026-12-09 05:07:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3076563 lines=6812
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6798 |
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
| `chromeBrowserPssKb` | {'int': 6798} |
| `chromeGpuPssKb` | {'int': 6798} |
| `chromeOtherPssKb` | {'int': 6798} |
| `chromeProcesses` | {'int': 6798} |
| `chromeProfiles` | {'int': 6798} |
| `chromeRendererMaxPssKb` | {'int': 6798} |
| `chromeRendererPssKb` | {'int': 6798} |
| `chromeRenderers` | {'int': 6798} |
| `chromeTabs` | {'int': 6798} |
| `chromeTabsProbedProfiles` | {'int': 6798} |
| `chromeUtilityPssKb` | {'int': 6798} |
| `desktopPssKb` | {'int': 6798} |
| `hostPssKb` | {'int': 6798} |
| `kind` | {'str': 6798} |
| `memAvailableKb` | {'int': 6798} |
| `memTotalKb` | {'int': 6798} |
| `otherPssKb` | {'int': 6798} |
| `processes` | {'int': 6798} |
| `pssFallbackProcesses` | {'int': 6798} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
