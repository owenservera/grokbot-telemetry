# sandbox_telemetry_parse — 2026-11-30 13:52:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1882022 lines=4166
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4158 |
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
| `chromeBrowserPssKb` | {'int': 4158} |
| `chromeGpuPssKb` | {'int': 4158} |
| `chromeOtherPssKb` | {'int': 4158} |
| `chromeProcesses` | {'int': 4158} |
| `chromeProfiles` | {'int': 4158} |
| `chromeRendererMaxPssKb` | {'int': 4158} |
| `chromeRendererPssKb` | {'int': 4158} |
| `chromeRenderers` | {'int': 4158} |
| `chromeTabs` | {'int': 4158} |
| `chromeTabsProbedProfiles` | {'int': 4158} |
| `chromeUtilityPssKb` | {'int': 4158} |
| `desktopPssKb` | {'int': 4158} |
| `hostPssKb` | {'int': 4158} |
| `kind` | {'str': 4158} |
| `memAvailableKb` | {'int': 4158} |
| `memTotalKb` | {'int': 4158} |
| `otherPssKb` | {'int': 4158} |
| `processes` | {'int': 4158} |
| `pssFallbackProcesses` | {'int': 4158} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
