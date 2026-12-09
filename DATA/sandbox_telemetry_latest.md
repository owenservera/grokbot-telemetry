# sandbox_telemetry_parse — 2026-12-09 20:43:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3382602 lines=7490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7474 |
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
| `chromeBrowserPssKb` | {'int': 7474} |
| `chromeGpuPssKb` | {'int': 7474} |
| `chromeOtherPssKb` | {'int': 7474} |
| `chromeProcesses` | {'int': 7474} |
| `chromeProfiles` | {'int': 7474} |
| `chromeRendererMaxPssKb` | {'int': 7474} |
| `chromeRendererPssKb` | {'int': 7474} |
| `chromeRenderers` | {'int': 7474} |
| `chromeTabs` | {'int': 7474} |
| `chromeTabsProbedProfiles` | {'int': 7474} |
| `chromeUtilityPssKb` | {'int': 7474} |
| `desktopPssKb` | {'int': 7474} |
| `hostPssKb` | {'int': 7474} |
| `kind` | {'str': 7474} |
| `memAvailableKb` | {'int': 7474} |
| `memTotalKb` | {'int': 7474} |
| `otherPssKb` | {'int': 7474} |
| `processes` | {'int': 7474} |
| `pssFallbackProcesses` | {'int': 7474} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
