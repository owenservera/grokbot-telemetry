# sandbox_telemetry_parse — 2026-12-08 12:04:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2747093 lines=6082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6070 |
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
| `chromeBrowserPssKb` | {'int': 6070} |
| `chromeGpuPssKb` | {'int': 6070} |
| `chromeOtherPssKb` | {'int': 6070} |
| `chromeProcesses` | {'int': 6070} |
| `chromeProfiles` | {'int': 6070} |
| `chromeRendererMaxPssKb` | {'int': 6070} |
| `chromeRendererPssKb` | {'int': 6070} |
| `chromeRenderers` | {'int': 6070} |
| `chromeTabs` | {'int': 6070} |
| `chromeTabsProbedProfiles` | {'int': 6070} |
| `chromeUtilityPssKb` | {'int': 6070} |
| `desktopPssKb` | {'int': 6070} |
| `hostPssKb` | {'int': 6070} |
| `kind` | {'str': 6070} |
| `memAvailableKb` | {'int': 6070} |
| `memTotalKb` | {'int': 6070} |
| `otherPssKb` | {'int': 6070} |
| `processes` | {'int': 6070} |
| `pssFallbackProcesses` | {'int': 6070} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
