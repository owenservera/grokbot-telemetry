# sandbox_telemetry_parse — 2026-12-08 17:56:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2856739 lines=6326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6312 |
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
| `chromeBrowserPssKb` | {'int': 6312} |
| `chromeGpuPssKb` | {'int': 6312} |
| `chromeOtherPssKb` | {'int': 6312} |
| `chromeProcesses` | {'int': 6312} |
| `chromeProfiles` | {'int': 6312} |
| `chromeRendererMaxPssKb` | {'int': 6312} |
| `chromeRendererPssKb` | {'int': 6312} |
| `chromeRenderers` | {'int': 6312} |
| `chromeTabs` | {'int': 6312} |
| `chromeTabsProbedProfiles` | {'int': 6312} |
| `chromeUtilityPssKb` | {'int': 6312} |
| `desktopPssKb` | {'int': 6312} |
| `hostPssKb` | {'int': 6312} |
| `kind` | {'str': 6312} |
| `memAvailableKb` | {'int': 6312} |
| `memTotalKb` | {'int': 6312} |
| `otherPssKb` | {'int': 6312} |
| `processes` | {'int': 6312} |
| `pssFallbackProcesses` | {'int': 6312} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
