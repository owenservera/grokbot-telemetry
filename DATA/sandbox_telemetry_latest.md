# sandbox_telemetry_parse — 2026-12-10 03:43:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3525091 lines=7805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7789 |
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
| `chromeBrowserPssKb` | {'int': 7789} |
| `chromeGpuPssKb` | {'int': 7789} |
| `chromeOtherPssKb` | {'int': 7789} |
| `chromeProcesses` | {'int': 7789} |
| `chromeProfiles` | {'int': 7789} |
| `chromeRendererMaxPssKb` | {'int': 7789} |
| `chromeRendererPssKb` | {'int': 7789} |
| `chromeRenderers` | {'int': 7789} |
| `chromeTabs` | {'int': 7789} |
| `chromeTabsProbedProfiles` | {'int': 7789} |
| `chromeUtilityPssKb` | {'int': 7789} |
| `desktopPssKb` | {'int': 7789} |
| `hostPssKb` | {'int': 7789} |
| `kind` | {'str': 7789} |
| `memAvailableKb` | {'int': 7789} |
| `memTotalKb` | {'int': 7789} |
| `otherPssKb` | {'int': 7789} |
| `processes` | {'int': 7789} |
| `pssFallbackProcesses` | {'int': 7789} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
