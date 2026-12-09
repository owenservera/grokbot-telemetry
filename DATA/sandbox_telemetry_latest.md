# sandbox_telemetry_parse — 2026-12-09 01:55:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3014614 lines=6675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6661 |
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
| `chromeBrowserPssKb` | {'int': 6661} |
| `chromeGpuPssKb` | {'int': 6661} |
| `chromeOtherPssKb` | {'int': 6661} |
| `chromeProcesses` | {'int': 6661} |
| `chromeProfiles` | {'int': 6661} |
| `chromeRendererMaxPssKb` | {'int': 6661} |
| `chromeRendererPssKb` | {'int': 6661} |
| `chromeRenderers` | {'int': 6661} |
| `chromeTabs` | {'int': 6661} |
| `chromeTabsProbedProfiles` | {'int': 6661} |
| `chromeUtilityPssKb` | {'int': 6661} |
| `desktopPssKb` | {'int': 6661} |
| `hostPssKb` | {'int': 6661} |
| `kind` | {'str': 6661} |
| `memAvailableKb` | {'int': 6661} |
| `memTotalKb` | {'int': 6661} |
| `otherPssKb` | {'int': 6661} |
| `processes` | {'int': 6661} |
| `pssFallbackProcesses` | {'int': 6661} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
