# sandbox_telemetry_parse — 2026-12-09 06:51:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3110026 lines=6886
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6872 |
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
| `chromeBrowserPssKb` | {'int': 6872} |
| `chromeGpuPssKb` | {'int': 6872} |
| `chromeOtherPssKb` | {'int': 6872} |
| `chromeProcesses` | {'int': 6872} |
| `chromeProfiles` | {'int': 6872} |
| `chromeRendererMaxPssKb` | {'int': 6872} |
| `chromeRendererPssKb` | {'int': 6872} |
| `chromeRenderers` | {'int': 6872} |
| `chromeTabs` | {'int': 6872} |
| `chromeTabsProbedProfiles` | {'int': 6872} |
| `chromeUtilityPssKb` | {'int': 6872} |
| `desktopPssKb` | {'int': 6872} |
| `hostPssKb` | {'int': 6872} |
| `kind` | {'str': 6872} |
| `memAvailableKb` | {'int': 6872} |
| `memTotalKb` | {'int': 6872} |
| `otherPssKb` | {'int': 6872} |
| `processes` | {'int': 6872} |
| `pssFallbackProcesses` | {'int': 6872} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
