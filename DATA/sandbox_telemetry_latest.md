# sandbox_telemetry_parse — 2026-12-08 18:49:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2870311 lines=6356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6342 |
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
| `chromeBrowserPssKb` | {'int': 6342} |
| `chromeGpuPssKb` | {'int': 6342} |
| `chromeOtherPssKb` | {'int': 6342} |
| `chromeProcesses` | {'int': 6342} |
| `chromeProfiles` | {'int': 6342} |
| `chromeRendererMaxPssKb` | {'int': 6342} |
| `chromeRendererPssKb` | {'int': 6342} |
| `chromeRenderers` | {'int': 6342} |
| `chromeTabs` | {'int': 6342} |
| `chromeTabsProbedProfiles` | {'int': 6342} |
| `chromeUtilityPssKb` | {'int': 6342} |
| `desktopPssKb` | {'int': 6342} |
| `hostPssKb` | {'int': 6342} |
| `kind` | {'str': 6342} |
| `memAvailableKb` | {'int': 6342} |
| `memTotalKb` | {'int': 6342} |
| `otherPssKb` | {'int': 6342} |
| `processes` | {'int': 6342} |
| `pssFallbackProcesses` | {'int': 6342} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
