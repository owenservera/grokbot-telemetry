# sandbox_telemetry_parse — 2026-12-08 23:52:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2972571 lines=6582
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6568 |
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
| `chromeBrowserPssKb` | {'int': 6568} |
| `chromeGpuPssKb` | {'int': 6568} |
| `chromeOtherPssKb` | {'int': 6568} |
| `chromeProcesses` | {'int': 6568} |
| `chromeProfiles` | {'int': 6568} |
| `chromeRendererMaxPssKb` | {'int': 6568} |
| `chromeRendererPssKb` | {'int': 6568} |
| `chromeRenderers` | {'int': 6568} |
| `chromeTabs` | {'int': 6568} |
| `chromeTabsProbedProfiles` | {'int': 6568} |
| `chromeUtilityPssKb` | {'int': 6568} |
| `desktopPssKb` | {'int': 6568} |
| `hostPssKb` | {'int': 6568} |
| `kind` | {'str': 6568} |
| `memAvailableKb` | {'int': 6568} |
| `memTotalKb` | {'int': 6568} |
| `otherPssKb` | {'int': 6568} |
| `processes` | {'int': 6568} |
| `pssFallbackProcesses` | {'int': 6568} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
