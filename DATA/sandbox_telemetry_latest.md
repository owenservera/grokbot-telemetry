# sandbox_telemetry_parse — 2026-12-09 21:19:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3394380 lines=7516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7500 |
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
| `chromeBrowserPssKb` | {'int': 7500} |
| `chromeGpuPssKb` | {'int': 7500} |
| `chromeOtherPssKb` | {'int': 7500} |
| `chromeProcesses` | {'int': 7500} |
| `chromeProfiles` | {'int': 7500} |
| `chromeRendererMaxPssKb` | {'int': 7500} |
| `chromeRendererPssKb` | {'int': 7500} |
| `chromeRenderers` | {'int': 7500} |
| `chromeTabs` | {'int': 7500} |
| `chromeTabsProbedProfiles` | {'int': 7500} |
| `chromeUtilityPssKb` | {'int': 7500} |
| `desktopPssKb` | {'int': 7500} |
| `hostPssKb` | {'int': 7500} |
| `kind` | {'str': 7500} |
| `memAvailableKb` | {'int': 7500} |
| `memTotalKb` | {'int': 7500} |
| `otherPssKb` | {'int': 7500} |
| `processes` | {'int': 7500} |
| `pssFallbackProcesses` | {'int': 7500} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
