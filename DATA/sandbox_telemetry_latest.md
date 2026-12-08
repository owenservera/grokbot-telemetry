# sandbox_telemetry_parse — 2026-12-08 14:03:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2783268 lines=6162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6150 |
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
| `chromeBrowserPssKb` | {'int': 6150} |
| `chromeGpuPssKb` | {'int': 6150} |
| `chromeOtherPssKb` | {'int': 6150} |
| `chromeProcesses` | {'int': 6150} |
| `chromeProfiles` | {'int': 6150} |
| `chromeRendererMaxPssKb` | {'int': 6150} |
| `chromeRendererPssKb` | {'int': 6150} |
| `chromeRenderers` | {'int': 6150} |
| `chromeTabs` | {'int': 6150} |
| `chromeTabsProbedProfiles` | {'int': 6150} |
| `chromeUtilityPssKb` | {'int': 6150} |
| `desktopPssKb` | {'int': 6150} |
| `hostPssKb` | {'int': 6150} |
| `kind` | {'str': 6150} |
| `memAvailableKb` | {'int': 6150} |
| `memTotalKb` | {'int': 6150} |
| `otherPssKb` | {'int': 6150} |
| `processes` | {'int': 6150} |
| `pssFallbackProcesses` | {'int': 6150} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
