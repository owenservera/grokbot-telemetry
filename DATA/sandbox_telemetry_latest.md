# sandbox_telemetry_parse — 2026-12-09 04:03:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3052143 lines=6758
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6744 |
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
| `chromeBrowserPssKb` | {'int': 6744} |
| `chromeGpuPssKb` | {'int': 6744} |
| `chromeOtherPssKb` | {'int': 6744} |
| `chromeProcesses` | {'int': 6744} |
| `chromeProfiles` | {'int': 6744} |
| `chromeRendererMaxPssKb` | {'int': 6744} |
| `chromeRendererPssKb` | {'int': 6744} |
| `chromeRenderers` | {'int': 6744} |
| `chromeTabs` | {'int': 6744} |
| `chromeTabsProbedProfiles` | {'int': 6744} |
| `chromeUtilityPssKb` | {'int': 6744} |
| `desktopPssKb` | {'int': 6744} |
| `hostPssKb` | {'int': 6744} |
| `kind` | {'str': 6744} |
| `memAvailableKb` | {'int': 6744} |
| `memTotalKb` | {'int': 6744} |
| `otherPssKb` | {'int': 6744} |
| `processes` | {'int': 6744} |
| `pssFallbackProcesses` | {'int': 6744} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
