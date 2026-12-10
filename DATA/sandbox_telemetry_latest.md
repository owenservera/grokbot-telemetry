# sandbox_telemetry_parse — 2026-12-10 01:32:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3477151 lines=7699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7683 |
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
| `chromeBrowserPssKb` | {'int': 7683} |
| `chromeGpuPssKb` | {'int': 7683} |
| `chromeOtherPssKb` | {'int': 7683} |
| `chromeProcesses` | {'int': 7683} |
| `chromeProfiles` | {'int': 7683} |
| `chromeRendererMaxPssKb` | {'int': 7683} |
| `chromeRendererPssKb` | {'int': 7683} |
| `chromeRenderers` | {'int': 7683} |
| `chromeTabs` | {'int': 7683} |
| `chromeTabsProbedProfiles` | {'int': 7683} |
| `chromeUtilityPssKb` | {'int': 7683} |
| `desktopPssKb` | {'int': 7683} |
| `hostPssKb` | {'int': 7683} |
| `kind` | {'str': 7683} |
| `memAvailableKb` | {'int': 7683} |
| `memTotalKb` | {'int': 7683} |
| `otherPssKb` | {'int': 7683} |
| `processes` | {'int': 7683} |
| `pssFallbackProcesses` | {'int': 7683} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
