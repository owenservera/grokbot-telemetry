# sandbox_telemetry_parse — 2026-12-06 00:40:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1546725 lines=3430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3418 |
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
| `chromeBrowserPssKb` | {'int': 3418} |
| `chromeGpuPssKb` | {'int': 3418} |
| `chromeOtherPssKb` | {'int': 3418} |
| `chromeProcesses` | {'int': 3418} |
| `chromeProfiles` | {'int': 3418} |
| `chromeRendererMaxPssKb` | {'int': 3418} |
| `chromeRendererPssKb` | {'int': 3418} |
| `chromeRenderers` | {'int': 3418} |
| `chromeTabs` | {'int': 3418} |
| `chromeTabsProbedProfiles` | {'int': 3418} |
| `chromeUtilityPssKb` | {'int': 3418} |
| `desktopPssKb` | {'int': 3418} |
| `hostPssKb` | {'int': 3418} |
| `kind` | {'str': 3418} |
| `memAvailableKb` | {'int': 3418} |
| `memTotalKb` | {'int': 3418} |
| `otherPssKb` | {'int': 3418} |
| `processes` | {'int': 3418} |
| `pssFallbackProcesses` | {'int': 3418} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
