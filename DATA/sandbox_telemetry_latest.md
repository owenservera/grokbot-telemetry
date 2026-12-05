# sandbox_telemetry_parse — 2026-12-05 06:55:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1225660 lines=2720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2708 |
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
| `chromeBrowserPssKb` | {'int': 2708} |
| `chromeGpuPssKb` | {'int': 2708} |
| `chromeOtherPssKb` | {'int': 2708} |
| `chromeProcesses` | {'int': 2708} |
| `chromeProfiles` | {'int': 2708} |
| `chromeRendererMaxPssKb` | {'int': 2708} |
| `chromeRendererPssKb` | {'int': 2708} |
| `chromeRenderers` | {'int': 2708} |
| `chromeTabs` | {'int': 2708} |
| `chromeTabsProbedProfiles` | {'int': 2708} |
| `chromeUtilityPssKb` | {'int': 2708} |
| `desktopPssKb` | {'int': 2708} |
| `hostPssKb` | {'int': 2708} |
| `kind` | {'str': 2708} |
| `memAvailableKb` | {'int': 2708} |
| `memTotalKb` | {'int': 2708} |
| `otherPssKb` | {'int': 2708} |
| `processes` | {'int': 2708} |
| `pssFallbackProcesses` | {'int': 2708} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
