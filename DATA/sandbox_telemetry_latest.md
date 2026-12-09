# sandbox_telemetry_parse — 2026-12-09 16:47:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3309216 lines=7328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7312 |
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
| `chromeBrowserPssKb` | {'int': 7312} |
| `chromeGpuPssKb` | {'int': 7312} |
| `chromeOtherPssKb` | {'int': 7312} |
| `chromeProcesses` | {'int': 7312} |
| `chromeProfiles` | {'int': 7312} |
| `chromeRendererMaxPssKb` | {'int': 7312} |
| `chromeRendererPssKb` | {'int': 7312} |
| `chromeRenderers` | {'int': 7312} |
| `chromeTabs` | {'int': 7312} |
| `chromeTabsProbedProfiles` | {'int': 7312} |
| `chromeUtilityPssKb` | {'int': 7312} |
| `desktopPssKb` | {'int': 7312} |
| `hostPssKb` | {'int': 7312} |
| `kind` | {'str': 7312} |
| `memAvailableKb` | {'int': 7312} |
| `memTotalKb` | {'int': 7312} |
| `otherPssKb` | {'int': 7312} |
| `processes` | {'int': 7312} |
| `pssFallbackProcesses` | {'int': 7312} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
