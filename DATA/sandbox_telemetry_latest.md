# sandbox_telemetry_parse — 2026-12-05 08:43:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1254593 lines=2784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2772 |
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
| `chromeBrowserPssKb` | {'int': 2772} |
| `chromeGpuPssKb` | {'int': 2772} |
| `chromeOtherPssKb` | {'int': 2772} |
| `chromeProcesses` | {'int': 2772} |
| `chromeProfiles` | {'int': 2772} |
| `chromeRendererMaxPssKb` | {'int': 2772} |
| `chromeRendererPssKb` | {'int': 2772} |
| `chromeRenderers` | {'int': 2772} |
| `chromeTabs` | {'int': 2772} |
| `chromeTabsProbedProfiles` | {'int': 2772} |
| `chromeUtilityPssKb` | {'int': 2772} |
| `desktopPssKb` | {'int': 2772} |
| `hostPssKb` | {'int': 2772} |
| `kind` | {'str': 2772} |
| `memAvailableKb` | {'int': 2772} |
| `memTotalKb` | {'int': 2772} |
| `otherPssKb` | {'int': 2772} |
| `processes` | {'int': 2772} |
| `pssFallbackProcesses` | {'int': 2772} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
