# sandbox_telemetry_parse — 2026-12-01 07:32:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2218531 lines=4910
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4902 |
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
| `chromeBrowserPssKb` | {'int': 4902} |
| `chromeGpuPssKb` | {'int': 4902} |
| `chromeOtherPssKb` | {'int': 4902} |
| `chromeProcesses` | {'int': 4902} |
| `chromeProfiles` | {'int': 4902} |
| `chromeRendererMaxPssKb` | {'int': 4902} |
| `chromeRendererPssKb` | {'int': 4902} |
| `chromeRenderers` | {'int': 4902} |
| `chromeTabs` | {'int': 4902} |
| `chromeTabsProbedProfiles` | {'int': 4902} |
| `chromeUtilityPssKb` | {'int': 4902} |
| `desktopPssKb` | {'int': 4902} |
| `hostPssKb` | {'int': 4902} |
| `kind` | {'str': 4902} |
| `memAvailableKb` | {'int': 4902} |
| `memTotalKb` | {'int': 4902} |
| `otherPssKb` | {'int': 4902} |
| `processes` | {'int': 4902} |
| `pssFallbackProcesses` | {'int': 4902} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
