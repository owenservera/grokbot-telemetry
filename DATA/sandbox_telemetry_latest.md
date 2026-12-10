# sandbox_telemetry_parse — 2026-12-10 19:12:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3843549 lines=8510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8492 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8492} |
| `chromeGpuPssKb` | {'int': 8492} |
| `chromeOtherPssKb` | {'int': 8492} |
| `chromeProcesses` | {'int': 8492} |
| `chromeProfiles` | {'int': 8492} |
| `chromeRendererMaxPssKb` | {'int': 8492} |
| `chromeRendererPssKb` | {'int': 8492} |
| `chromeRenderers` | {'int': 8492} |
| `chromeTabs` | {'int': 8492} |
| `chromeTabsProbedProfiles` | {'int': 8492} |
| `chromeUtilityPssKb` | {'int': 8492} |
| `desktopPssKb` | {'int': 8492} |
| `hostPssKb` | {'int': 8492} |
| `kind` | {'str': 8492} |
| `memAvailableKb` | {'int': 8492} |
| `memTotalKb` | {'int': 8492} |
| `otherPssKb` | {'int': 8492} |
| `processes` | {'int': 8492} |
| `pssFallbackProcesses` | {'int': 8492} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
