# sandbox_telemetry_parse — 2026-12-08 01:38:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2520372 lines=5581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5569 |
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
| `chromeBrowserPssKb` | {'int': 5569} |
| `chromeGpuPssKb` | {'int': 5569} |
| `chromeOtherPssKb` | {'int': 5569} |
| `chromeProcesses` | {'int': 5569} |
| `chromeProfiles` | {'int': 5569} |
| `chromeRendererMaxPssKb` | {'int': 5569} |
| `chromeRendererPssKb` | {'int': 5569} |
| `chromeRenderers` | {'int': 5569} |
| `chromeTabs` | {'int': 5569} |
| `chromeTabsProbedProfiles` | {'int': 5569} |
| `chromeUtilityPssKb` | {'int': 5569} |
| `desktopPssKb` | {'int': 5569} |
| `hostPssKb` | {'int': 5569} |
| `kind` | {'str': 5569} |
| `memAvailableKb` | {'int': 5569} |
| `memTotalKb` | {'int': 5569} |
| `otherPssKb` | {'int': 5569} |
| `processes` | {'int': 5569} |
| `pssFallbackProcesses` | {'int': 5569} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
