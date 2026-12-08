# sandbox_telemetry_parse — 2026-12-08 20:00:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2895202 lines=6411
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6397 |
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
| `chromeBrowserPssKb` | {'int': 6397} |
| `chromeGpuPssKb` | {'int': 6397} |
| `chromeOtherPssKb` | {'int': 6397} |
| `chromeProcesses` | {'int': 6397} |
| `chromeProfiles` | {'int': 6397} |
| `chromeRendererMaxPssKb` | {'int': 6397} |
| `chromeRendererPssKb` | {'int': 6397} |
| `chromeRenderers` | {'int': 6397} |
| `chromeTabs` | {'int': 6397} |
| `chromeTabsProbedProfiles` | {'int': 6397} |
| `chromeUtilityPssKb` | {'int': 6397} |
| `desktopPssKb` | {'int': 6397} |
| `hostPssKb` | {'int': 6397} |
| `kind` | {'str': 6397} |
| `memAvailableKb` | {'int': 6397} |
| `memTotalKb` | {'int': 6397} |
| `otherPssKb` | {'int': 6397} |
| `processes` | {'int': 6397} |
| `pssFallbackProcesses` | {'int': 6397} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
