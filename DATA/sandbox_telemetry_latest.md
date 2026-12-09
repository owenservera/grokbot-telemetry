# sandbox_telemetry_parse — 2026-12-09 07:21:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3118163 lines=6904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6890 |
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
| `chromeBrowserPssKb` | {'int': 6890} |
| `chromeGpuPssKb` | {'int': 6890} |
| `chromeOtherPssKb` | {'int': 6890} |
| `chromeProcesses` | {'int': 6890} |
| `chromeProfiles` | {'int': 6890} |
| `chromeRendererMaxPssKb` | {'int': 6890} |
| `chromeRendererPssKb` | {'int': 6890} |
| `chromeRenderers` | {'int': 6890} |
| `chromeTabs` | {'int': 6890} |
| `chromeTabsProbedProfiles` | {'int': 6890} |
| `chromeUtilityPssKb` | {'int': 6890} |
| `desktopPssKb` | {'int': 6890} |
| `hostPssKb` | {'int': 6890} |
| `kind` | {'str': 6890} |
| `memAvailableKb` | {'int': 6890} |
| `memTotalKb` | {'int': 6890} |
| `otherPssKb` | {'int': 6890} |
| `processes` | {'int': 6890} |
| `pssFallbackProcesses` | {'int': 6890} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
