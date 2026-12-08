# sandbox_telemetry_parse — 2026-12-08 06:04:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2619982 lines=5801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5789 |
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
| `chromeBrowserPssKb` | {'int': 5789} |
| `chromeGpuPssKb` | {'int': 5789} |
| `chromeOtherPssKb` | {'int': 5789} |
| `chromeProcesses` | {'int': 5789} |
| `chromeProfiles` | {'int': 5789} |
| `chromeRendererMaxPssKb` | {'int': 5789} |
| `chromeRendererPssKb` | {'int': 5789} |
| `chromeRenderers` | {'int': 5789} |
| `chromeTabs` | {'int': 5789} |
| `chromeTabsProbedProfiles` | {'int': 5789} |
| `chromeUtilityPssKb` | {'int': 5789} |
| `desktopPssKb` | {'int': 5789} |
| `hostPssKb` | {'int': 5789} |
| `kind` | {'str': 5789} |
| `memAvailableKb` | {'int': 5789} |
| `memTotalKb` | {'int': 5789} |
| `otherPssKb` | {'int': 5789} |
| `processes` | {'int': 5789} |
| `pssFallbackProcesses` | {'int': 5789} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
