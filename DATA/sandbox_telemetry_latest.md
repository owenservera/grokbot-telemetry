# sandbox_telemetry_parse — 2026-12-08 16:34:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2836818 lines=6282
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6268 |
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
| `chromeBrowserPssKb` | {'int': 6268} |
| `chromeGpuPssKb` | {'int': 6268} |
| `chromeOtherPssKb` | {'int': 6268} |
| `chromeProcesses` | {'int': 6268} |
| `chromeProfiles` | {'int': 6268} |
| `chromeRendererMaxPssKb` | {'int': 6268} |
| `chromeRendererPssKb` | {'int': 6268} |
| `chromeRenderers` | {'int': 6268} |
| `chromeTabs` | {'int': 6268} |
| `chromeTabsProbedProfiles` | {'int': 6268} |
| `chromeUtilityPssKb` | {'int': 6268} |
| `desktopPssKb` | {'int': 6268} |
| `hostPssKb` | {'int': 6268} |
| `kind` | {'str': 6268} |
| `memAvailableKb` | {'int': 6268} |
| `memTotalKb` | {'int': 6268} |
| `otherPssKb` | {'int': 6268} |
| `processes` | {'int': 6268} |
| `pssFallbackProcesses` | {'int': 6268} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
