# sandbox_telemetry_parse — 2026-12-04 00:25:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=652128 lines=1450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1440 |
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
| `chromeBrowserPssKb` | {'int': 1440} |
| `chromeGpuPssKb` | {'int': 1440} |
| `chromeOtherPssKb` | {'int': 1440} |
| `chromeProcesses` | {'int': 1440} |
| `chromeProfiles` | {'int': 1440} |
| `chromeRendererMaxPssKb` | {'int': 1440} |
| `chromeRendererPssKb` | {'int': 1440} |
| `chromeRenderers` | {'int': 1440} |
| `chromeTabs` | {'int': 1440} |
| `chromeTabsProbedProfiles` | {'int': 1440} |
| `chromeUtilityPssKb` | {'int': 1440} |
| `desktopPssKb` | {'int': 1440} |
| `hostPssKb` | {'int': 1440} |
| `kind` | {'str': 1440} |
| `memAvailableKb` | {'int': 1440} |
| `memTotalKb` | {'int': 1440} |
| `otherPssKb` | {'int': 1440} |
| `processes` | {'int': 1440} |
| `pssFallbackProcesses` | {'int': 1440} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
