# sandbox_telemetry_parse — 2026-12-11 00:06:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3944096 lines=8732
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8714 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8714} |
| `chromeGpuPssKb` | {'int': 8714} |
| `chromeOtherPssKb` | {'int': 8714} |
| `chromeProcesses` | {'int': 8714} |
| `chromeProfiles` | {'int': 8714} |
| `chromeRendererMaxPssKb` | {'int': 8714} |
| `chromeRendererPssKb` | {'int': 8714} |
| `chromeRenderers` | {'int': 8714} |
| `chromeTabs` | {'int': 8714} |
| `chromeTabsProbedProfiles` | {'int': 8714} |
| `chromeUtilityPssKb` | {'int': 8714} |
| `desktopPssKb` | {'int': 8714} |
| `hostPssKb` | {'int': 8714} |
| `kind` | {'str': 8714} |
| `memAvailableKb` | {'int': 8714} |
| `memTotalKb` | {'int': 8714} |
| `otherPssKb` | {'int': 8714} |
| `processes` | {'int': 8714} |
| `pssFallbackProcesses` | {'int': 8714} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
