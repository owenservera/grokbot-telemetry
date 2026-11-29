# sandbox_telemetry_parse — 2026-11-29 12:45:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1394669 lines=3089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3081 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3081} |
| `chromeGpuPssKb` | {'int': 3081} |
| `chromeOtherPssKb` | {'int': 3081} |
| `chromeProcesses` | {'int': 3081} |
| `chromeProfiles` | {'int': 3081} |
| `chromeRendererMaxPssKb` | {'int': 3081} |
| `chromeRendererPssKb` | {'int': 3081} |
| `chromeRenderers` | {'int': 3081} |
| `chromeTabs` | {'int': 3081} |
| `chromeTabsProbedProfiles` | {'int': 3081} |
| `chromeUtilityPssKb` | {'int': 3081} |
| `desktopPssKb` | {'int': 3081} |
| `hostPssKb` | {'int': 3081} |
| `kind` | {'str': 3081} |
| `memAvailableKb` | {'int': 3081} |
| `memTotalKb` | {'int': 3081} |
| `otherPssKb` | {'int': 3081} |
| `processes` | {'int': 3081} |
| `pssFallbackProcesses` | {'int': 3081} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
