# sandbox_telemetry_parse — 2026-12-10 08:26:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3626462 lines=8029
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8013 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8013} |
| `chromeGpuPssKb` | {'int': 8013} |
| `chromeOtherPssKb` | {'int': 8013} |
| `chromeProcesses` | {'int': 8013} |
| `chromeProfiles` | {'int': 8013} |
| `chromeRendererMaxPssKb` | {'int': 8013} |
| `chromeRendererPssKb` | {'int': 8013} |
| `chromeRenderers` | {'int': 8013} |
| `chromeTabs` | {'int': 8013} |
| `chromeTabsProbedProfiles` | {'int': 8013} |
| `chromeUtilityPssKb` | {'int': 8013} |
| `desktopPssKb` | {'int': 8013} |
| `hostPssKb` | {'int': 8013} |
| `kind` | {'str': 8013} |
| `memAvailableKb` | {'int': 8013} |
| `memTotalKb` | {'int': 8013} |
| `otherPssKb` | {'int': 8013} |
| `processes` | {'int': 8013} |
| `pssFallbackProcesses` | {'int': 8013} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
