# sandbox_telemetry_parse — 2026-12-06 13:10:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1781490 lines=3949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3937 |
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
| `chromeBrowserPssKb` | {'int': 3937} |
| `chromeGpuPssKb` | {'int': 3937} |
| `chromeOtherPssKb` | {'int': 3937} |
| `chromeProcesses` | {'int': 3937} |
| `chromeProfiles` | {'int': 3937} |
| `chromeRendererMaxPssKb` | {'int': 3937} |
| `chromeRendererPssKb` | {'int': 3937} |
| `chromeRenderers` | {'int': 3937} |
| `chromeTabs` | {'int': 3937} |
| `chromeTabsProbedProfiles` | {'int': 3937} |
| `chromeUtilityPssKb` | {'int': 3937} |
| `desktopPssKb` | {'int': 3937} |
| `hostPssKb` | {'int': 3937} |
| `kind` | {'str': 3937} |
| `memAvailableKb` | {'int': 3937} |
| `memTotalKb` | {'int': 3937} |
| `otherPssKb` | {'int': 3937} |
| `processes` | {'int': 3937} |
| `pssFallbackProcesses` | {'int': 3937} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
