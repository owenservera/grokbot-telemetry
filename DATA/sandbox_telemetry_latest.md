# sandbox_telemetry_parse — 2026-12-05 16:32:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1395235 lines=3095
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3083 |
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
| `chromeBrowserPssKb` | {'int': 3083} |
| `chromeGpuPssKb` | {'int': 3083} |
| `chromeOtherPssKb` | {'int': 3083} |
| `chromeProcesses` | {'int': 3083} |
| `chromeProfiles` | {'int': 3083} |
| `chromeRendererMaxPssKb` | {'int': 3083} |
| `chromeRendererPssKb` | {'int': 3083} |
| `chromeRenderers` | {'int': 3083} |
| `chromeTabs` | {'int': 3083} |
| `chromeTabsProbedProfiles` | {'int': 3083} |
| `chromeUtilityPssKb` | {'int': 3083} |
| `desktopPssKb` | {'int': 3083} |
| `hostPssKb` | {'int': 3083} |
| `kind` | {'str': 3083} |
| `memAvailableKb` | {'int': 3083} |
| `memTotalKb` | {'int': 3083} |
| `otherPssKb` | {'int': 3083} |
| `processes` | {'int': 3083} |
| `pssFallbackProcesses` | {'int': 3083} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
