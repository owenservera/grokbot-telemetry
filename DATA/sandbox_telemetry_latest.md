# sandbox_telemetry_parse — 2026-12-06 01:45:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1568437 lines=3478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3466 |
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
| `chromeBrowserPssKb` | {'int': 3466} |
| `chromeGpuPssKb` | {'int': 3466} |
| `chromeOtherPssKb` | {'int': 3466} |
| `chromeProcesses` | {'int': 3466} |
| `chromeProfiles` | {'int': 3466} |
| `chromeRendererMaxPssKb` | {'int': 3466} |
| `chromeRendererPssKb` | {'int': 3466} |
| `chromeRenderers` | {'int': 3466} |
| `chromeTabs` | {'int': 3466} |
| `chromeTabsProbedProfiles` | {'int': 3466} |
| `chromeUtilityPssKb` | {'int': 3466} |
| `desktopPssKb` | {'int': 3466} |
| `hostPssKb` | {'int': 3466} |
| `kind` | {'str': 3466} |
| `memAvailableKb` | {'int': 3466} |
| `memTotalKb` | {'int': 3466} |
| `otherPssKb` | {'int': 3466} |
| `processes` | {'int': 3466} |
| `pssFallbackProcesses` | {'int': 3466} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
