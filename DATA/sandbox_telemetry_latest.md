# sandbox_telemetry_parse — 2026-12-07 13:06:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2269493 lines=5027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5015 |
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
| `chromeBrowserPssKb` | {'int': 5015} |
| `chromeGpuPssKb` | {'int': 5015} |
| `chromeOtherPssKb` | {'int': 5015} |
| `chromeProcesses` | {'int': 5015} |
| `chromeProfiles` | {'int': 5015} |
| `chromeRendererMaxPssKb` | {'int': 5015} |
| `chromeRendererPssKb` | {'int': 5015} |
| `chromeRenderers` | {'int': 5015} |
| `chromeTabs` | {'int': 5015} |
| `chromeTabsProbedProfiles` | {'int': 5015} |
| `chromeUtilityPssKb` | {'int': 5015} |
| `desktopPssKb` | {'int': 5015} |
| `hostPssKb` | {'int': 5015} |
| `kind` | {'str': 5015} |
| `memAvailableKb` | {'int': 5015} |
| `memTotalKb` | {'int': 5015} |
| `otherPssKb` | {'int': 5015} |
| `processes` | {'int': 5015} |
| `pssFallbackProcesses` | {'int': 5015} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
