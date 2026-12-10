# sandbox_telemetry_parse — 2026-12-10 05:48:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3570768 lines=7906
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7890 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7890} |
| `chromeGpuPssKb` | {'int': 7890} |
| `chromeOtherPssKb` | {'int': 7890} |
| `chromeProcesses` | {'int': 7890} |
| `chromeProfiles` | {'int': 7890} |
| `chromeRendererMaxPssKb` | {'int': 7890} |
| `chromeRendererPssKb` | {'int': 7890} |
| `chromeRenderers` | {'int': 7890} |
| `chromeTabs` | {'int': 7890} |
| `chromeTabsProbedProfiles` | {'int': 7890} |
| `chromeUtilityPssKb` | {'int': 7890} |
| `desktopPssKb` | {'int': 7890} |
| `hostPssKb` | {'int': 7890} |
| `kind` | {'str': 7890} |
| `memAvailableKb` | {'int': 7890} |
| `memTotalKb` | {'int': 7890} |
| `otherPssKb` | {'int': 7890} |
| `processes` | {'int': 7890} |
| `pssFallbackProcesses` | {'int': 7890} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
