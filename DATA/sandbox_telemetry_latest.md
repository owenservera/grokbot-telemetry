# sandbox_telemetry_parse — 2026-12-01 11:44:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2299478 lines=5089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5081 |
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
| `chromeBrowserPssKb` | {'int': 5081} |
| `chromeGpuPssKb` | {'int': 5081} |
| `chromeOtherPssKb` | {'int': 5081} |
| `chromeProcesses` | {'int': 5081} |
| `chromeProfiles` | {'int': 5081} |
| `chromeRendererMaxPssKb` | {'int': 5081} |
| `chromeRendererPssKb` | {'int': 5081} |
| `chromeRenderers` | {'int': 5081} |
| `chromeTabs` | {'int': 5081} |
| `chromeTabsProbedProfiles` | {'int': 5081} |
| `chromeUtilityPssKb` | {'int': 5081} |
| `desktopPssKb` | {'int': 5081} |
| `hostPssKb` | {'int': 5081} |
| `kind` | {'str': 5081} |
| `memAvailableKb` | {'int': 5081} |
| `memTotalKb` | {'int': 5081} |
| `otherPssKb` | {'int': 5081} |
| `processes` | {'int': 5081} |
| `pssFallbackProcesses` | {'int': 5081} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
