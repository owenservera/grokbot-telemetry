# sandbox_telemetry_parse — 2026-12-05 15:30:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1374882 lines=3050
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3038 |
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
| `chromeBrowserPssKb` | {'int': 3038} |
| `chromeGpuPssKb` | {'int': 3038} |
| `chromeOtherPssKb` | {'int': 3038} |
| `chromeProcesses` | {'int': 3038} |
| `chromeProfiles` | {'int': 3038} |
| `chromeRendererMaxPssKb` | {'int': 3038} |
| `chromeRendererPssKb` | {'int': 3038} |
| `chromeRenderers` | {'int': 3038} |
| `chromeTabs` | {'int': 3038} |
| `chromeTabsProbedProfiles` | {'int': 3038} |
| `chromeUtilityPssKb` | {'int': 3038} |
| `desktopPssKb` | {'int': 3038} |
| `hostPssKb` | {'int': 3038} |
| `kind` | {'str': 3038} |
| `memAvailableKb` | {'int': 3038} |
| `memTotalKb` | {'int': 3038} |
| `otherPssKb` | {'int': 3038} |
| `processes` | {'int': 3038} |
| `pssFallbackProcesses` | {'int': 3038} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
