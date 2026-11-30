# sandbox_telemetry_parse — 2026-11-30 13:15:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1867979 lines=4135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4127 |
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
| `chromeBrowserPssKb` | {'int': 4127} |
| `chromeGpuPssKb` | {'int': 4127} |
| `chromeOtherPssKb` | {'int': 4127} |
| `chromeProcesses` | {'int': 4127} |
| `chromeProfiles` | {'int': 4127} |
| `chromeRendererMaxPssKb` | {'int': 4127} |
| `chromeRendererPssKb` | {'int': 4127} |
| `chromeRenderers` | {'int': 4127} |
| `chromeTabs` | {'int': 4127} |
| `chromeTabsProbedProfiles` | {'int': 4127} |
| `chromeUtilityPssKb` | {'int': 4127} |
| `desktopPssKb` | {'int': 4127} |
| `hostPssKb` | {'int': 4127} |
| `kind` | {'str': 4127} |
| `memAvailableKb` | {'int': 4127} |
| `memTotalKb` | {'int': 4127} |
| `otherPssKb` | {'int': 4127} |
| `processes` | {'int': 4127} |
| `pssFallbackProcesses` | {'int': 4127} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
