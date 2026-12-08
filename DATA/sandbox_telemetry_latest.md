# sandbox_telemetry_parse — 2026-12-08 05:26:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2605041 lines=5768
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5756 |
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
| `chromeBrowserPssKb` | {'int': 5756} |
| `chromeGpuPssKb` | {'int': 5756} |
| `chromeOtherPssKb` | {'int': 5756} |
| `chromeProcesses` | {'int': 5756} |
| `chromeProfiles` | {'int': 5756} |
| `chromeRendererMaxPssKb` | {'int': 5756} |
| `chromeRendererPssKb` | {'int': 5756} |
| `chromeRenderers` | {'int': 5756} |
| `chromeTabs` | {'int': 5756} |
| `chromeTabsProbedProfiles` | {'int': 5756} |
| `chromeUtilityPssKb` | {'int': 5756} |
| `desktopPssKb` | {'int': 5756} |
| `hostPssKb` | {'int': 5756} |
| `kind` | {'str': 5756} |
| `memAvailableKb` | {'int': 5756} |
| `memTotalKb` | {'int': 5756} |
| `otherPssKb` | {'int': 5756} |
| `processes` | {'int': 5756} |
| `pssFallbackProcesses` | {'int': 5756} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
