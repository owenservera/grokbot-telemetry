# sandbox_telemetry_parse — 2026-12-05 10:27:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1283525 lines=2848
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2836 |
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
| `chromeBrowserPssKb` | {'int': 2836} |
| `chromeGpuPssKb` | {'int': 2836} |
| `chromeOtherPssKb` | {'int': 2836} |
| `chromeProcesses` | {'int': 2836} |
| `chromeProfiles` | {'int': 2836} |
| `chromeRendererMaxPssKb` | {'int': 2836} |
| `chromeRendererPssKb` | {'int': 2836} |
| `chromeRenderers` | {'int': 2836} |
| `chromeTabs` | {'int': 2836} |
| `chromeTabsProbedProfiles` | {'int': 2836} |
| `chromeUtilityPssKb` | {'int': 2836} |
| `desktopPssKb` | {'int': 2836} |
| `hostPssKb` | {'int': 2836} |
| `kind` | {'str': 2836} |
| `memAvailableKb` | {'int': 2836} |
| `memTotalKb` | {'int': 2836} |
| `otherPssKb` | {'int': 2836} |
| `processes` | {'int': 2836} |
| `pssFallbackProcesses` | {'int': 2836} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
