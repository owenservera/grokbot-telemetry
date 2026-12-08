# sandbox_telemetry_parse — 2026-12-08 08:15:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2665657 lines=5902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5890 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5890} |
| `chromeGpuPssKb` | {'int': 5890} |
| `chromeOtherPssKb` | {'int': 5890} |
| `chromeProcesses` | {'int': 5890} |
| `chromeProfiles` | {'int': 5890} |
| `chromeRendererMaxPssKb` | {'int': 5890} |
| `chromeRendererPssKb` | {'int': 5890} |
| `chromeRenderers` | {'int': 5890} |
| `chromeTabs` | {'int': 5890} |
| `chromeTabsProbedProfiles` | {'int': 5890} |
| `chromeUtilityPssKb` | {'int': 5890} |
| `desktopPssKb` | {'int': 5890} |
| `hostPssKb` | {'int': 5890} |
| `kind` | {'str': 5890} |
| `memAvailableKb` | {'int': 5890} |
| `memTotalKb` | {'int': 5890} |
| `otherPssKb` | {'int': 5890} |
| `processes` | {'int': 5890} |
| `pssFallbackProcesses` | {'int': 5890} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
