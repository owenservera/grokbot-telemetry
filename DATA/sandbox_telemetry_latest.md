# sandbox_telemetry_parse — 2026-12-08 17:32:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2849955 lines=6311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6297 |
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
| `chromeBrowserPssKb` | {'int': 6297} |
| `chromeGpuPssKb` | {'int': 6297} |
| `chromeOtherPssKb` | {'int': 6297} |
| `chromeProcesses` | {'int': 6297} |
| `chromeProfiles` | {'int': 6297} |
| `chromeRendererMaxPssKb` | {'int': 6297} |
| `chromeRendererPssKb` | {'int': 6297} |
| `chromeRenderers` | {'int': 6297} |
| `chromeTabs` | {'int': 6297} |
| `chromeTabsProbedProfiles` | {'int': 6297} |
| `chromeUtilityPssKb` | {'int': 6297} |
| `desktopPssKb` | {'int': 6297} |
| `hostPssKb` | {'int': 6297} |
| `kind` | {'str': 6297} |
| `memAvailableKb` | {'int': 6297} |
| `memTotalKb` | {'int': 6297} |
| `otherPssKb` | {'int': 6297} |
| `processes` | {'int': 6297} |
| `pssFallbackProcesses` | {'int': 6297} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
