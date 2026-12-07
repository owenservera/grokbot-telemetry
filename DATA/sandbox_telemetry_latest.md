# sandbox_telemetry_parse — 2026-12-07 23:51:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2478264 lines=5488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5476 |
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
| `chromeBrowserPssKb` | {'int': 5476} |
| `chromeGpuPssKb` | {'int': 5476} |
| `chromeOtherPssKb` | {'int': 5476} |
| `chromeProcesses` | {'int': 5476} |
| `chromeProfiles` | {'int': 5476} |
| `chromeRendererMaxPssKb` | {'int': 5476} |
| `chromeRendererPssKb` | {'int': 5476} |
| `chromeRenderers` | {'int': 5476} |
| `chromeTabs` | {'int': 5476} |
| `chromeTabsProbedProfiles` | {'int': 5476} |
| `chromeUtilityPssKb` | {'int': 5476} |
| `desktopPssKb` | {'int': 5476} |
| `hostPssKb` | {'int': 5476} |
| `kind` | {'str': 5476} |
| `memAvailableKb` | {'int': 5476} |
| `memTotalKb` | {'int': 5476} |
| `otherPssKb` | {'int': 5476} |
| `processes` | {'int': 5476} |
| `pssFallbackProcesses` | {'int': 5476} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
