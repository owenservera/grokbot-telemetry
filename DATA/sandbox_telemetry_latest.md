# sandbox_telemetry_parse — 2026-12-10 14:46:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3753277 lines=8309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8293 |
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
| `chromeBrowserPssKb` | {'int': 8293} |
| `chromeGpuPssKb` | {'int': 8293} |
| `chromeOtherPssKb` | {'int': 8293} |
| `chromeProcesses` | {'int': 8293} |
| `chromeProfiles` | {'int': 8293} |
| `chromeRendererMaxPssKb` | {'int': 8293} |
| `chromeRendererPssKb` | {'int': 8293} |
| `chromeRenderers` | {'int': 8293} |
| `chromeTabs` | {'int': 8293} |
| `chromeTabsProbedProfiles` | {'int': 8293} |
| `chromeUtilityPssKb` | {'int': 8293} |
| `desktopPssKb` | {'int': 8293} |
| `hostPssKb` | {'int': 8293} |
| `kind` | {'str': 8293} |
| `memAvailableKb` | {'int': 8293} |
| `memTotalKb` | {'int': 8293} |
| `otherPssKb` | {'int': 8293} |
| `processes` | {'int': 8293} |
| `pssFallbackProcesses` | {'int': 8293} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
