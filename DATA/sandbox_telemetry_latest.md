# sandbox_telemetry_parse — 2026-11-29 17:59:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1500598 lines=3323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3315 |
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
| `chromeBrowserPssKb` | {'int': 3315} |
| `chromeGpuPssKb` | {'int': 3315} |
| `chromeOtherPssKb` | {'int': 3315} |
| `chromeProcesses` | {'int': 3315} |
| `chromeProfiles` | {'int': 3315} |
| `chromeRendererMaxPssKb` | {'int': 3315} |
| `chromeRendererPssKb` | {'int': 3315} |
| `chromeRenderers` | {'int': 3315} |
| `chromeTabs` | {'int': 3315} |
| `chromeTabsProbedProfiles` | {'int': 3315} |
| `chromeUtilityPssKb` | {'int': 3315} |
| `desktopPssKb` | {'int': 3315} |
| `hostPssKb` | {'int': 3315} |
| `kind` | {'str': 3315} |
| `memAvailableKb` | {'int': 3315} |
| `memTotalKb` | {'int': 3315} |
| `otherPssKb` | {'int': 3315} |
| `processes` | {'int': 3315} |
| `pssFallbackProcesses` | {'int': 3315} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
