# sandbox_telemetry_parse — 2026-12-08 20:47:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2911483 lines=6447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6433 |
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
| `chromeBrowserPssKb` | {'int': 6433} |
| `chromeGpuPssKb` | {'int': 6433} |
| `chromeOtherPssKb` | {'int': 6433} |
| `chromeProcesses` | {'int': 6433} |
| `chromeProfiles` | {'int': 6433} |
| `chromeRendererMaxPssKb` | {'int': 6433} |
| `chromeRendererPssKb` | {'int': 6433} |
| `chromeRenderers` | {'int': 6433} |
| `chromeTabs` | {'int': 6433} |
| `chromeTabsProbedProfiles` | {'int': 6433} |
| `chromeUtilityPssKb` | {'int': 6433} |
| `desktopPssKb` | {'int': 6433} |
| `hostPssKb` | {'int': 6433} |
| `kind` | {'str': 6433} |
| `memAvailableKb` | {'int': 6433} |
| `memTotalKb` | {'int': 6433} |
| `otherPssKb` | {'int': 6433} |
| `processes` | {'int': 6433} |
| `pssFallbackProcesses` | {'int': 6433} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
