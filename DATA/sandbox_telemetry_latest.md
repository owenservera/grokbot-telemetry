# sandbox_telemetry_parse — 2026-12-04 03:07:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=701421 lines=1559
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1549 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1549} |
| `chromeGpuPssKb` | {'int': 1549} |
| `chromeOtherPssKb` | {'int': 1549} |
| `chromeProcesses` | {'int': 1549} |
| `chromeProfiles` | {'int': 1549} |
| `chromeRendererMaxPssKb` | {'int': 1549} |
| `chromeRendererPssKb` | {'int': 1549} |
| `chromeRenderers` | {'int': 1549} |
| `chromeTabs` | {'int': 1549} |
| `chromeTabsProbedProfiles` | {'int': 1549} |
| `chromeUtilityPssKb` | {'int': 1549} |
| `desktopPssKb` | {'int': 1549} |
| `hostPssKb` | {'int': 1549} |
| `kind` | {'str': 1549} |
| `memAvailableKb` | {'int': 1549} |
| `memTotalKb` | {'int': 1549} |
| `otherPssKb` | {'int': 1549} |
| `processes` | {'int': 1549} |
| `pssFallbackProcesses` | {'int': 1549} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
