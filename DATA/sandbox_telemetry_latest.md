# sandbox_telemetry_parse — 2026-12-06 15:23:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1820832 lines=4036
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4024 |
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
| `chromeBrowserPssKb` | {'int': 4024} |
| `chromeGpuPssKb` | {'int': 4024} |
| `chromeOtherPssKb` | {'int': 4024} |
| `chromeProcesses` | {'int': 4024} |
| `chromeProfiles` | {'int': 4024} |
| `chromeRendererMaxPssKb` | {'int': 4024} |
| `chromeRendererPssKb` | {'int': 4024} |
| `chromeRenderers` | {'int': 4024} |
| `chromeTabs` | {'int': 4024} |
| `chromeTabsProbedProfiles` | {'int': 4024} |
| `chromeUtilityPssKb` | {'int': 4024} |
| `desktopPssKb` | {'int': 4024} |
| `hostPssKb` | {'int': 4024} |
| `kind` | {'str': 4024} |
| `memAvailableKb` | {'int': 4024} |
| `memTotalKb` | {'int': 4024} |
| `otherPssKb` | {'int': 4024} |
| `processes` | {'int': 4024} |
| `pssFallbackProcesses` | {'int': 4024} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
