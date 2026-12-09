# sandbox_telemetry_parse — 2026-12-09 12:51:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3228503 lines=7148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7134 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7134} |
| `chromeGpuPssKb` | {'int': 7134} |
| `chromeOtherPssKb` | {'int': 7134} |
| `chromeProcesses` | {'int': 7134} |
| `chromeProfiles` | {'int': 7134} |
| `chromeRendererMaxPssKb` | {'int': 7134} |
| `chromeRendererPssKb` | {'int': 7134} |
| `chromeRenderers` | {'int': 7134} |
| `chromeTabs` | {'int': 7134} |
| `chromeTabsProbedProfiles` | {'int': 7134} |
| `chromeUtilityPssKb` | {'int': 7134} |
| `desktopPssKb` | {'int': 7134} |
| `hostPssKb` | {'int': 7134} |
| `kind` | {'str': 7134} |
| `memAvailableKb` | {'int': 7134} |
| `memTotalKb` | {'int': 7134} |
| `otherPssKb` | {'int': 7134} |
| `processes` | {'int': 7134} |
| `pssFallbackProcesses` | {'int': 7134} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
