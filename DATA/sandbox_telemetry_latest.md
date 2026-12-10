# sandbox_telemetry_parse — 2026-12-10 03:59:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3530515 lines=7817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7801 |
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
| `chromeBrowserPssKb` | {'int': 7801} |
| `chromeGpuPssKb` | {'int': 7801} |
| `chromeOtherPssKb` | {'int': 7801} |
| `chromeProcesses` | {'int': 7801} |
| `chromeProfiles` | {'int': 7801} |
| `chromeRendererMaxPssKb` | {'int': 7801} |
| `chromeRendererPssKb` | {'int': 7801} |
| `chromeRenderers` | {'int': 7801} |
| `chromeTabs` | {'int': 7801} |
| `chromeTabsProbedProfiles` | {'int': 7801} |
| `chromeUtilityPssKb` | {'int': 7801} |
| `desktopPssKb` | {'int': 7801} |
| `hostPssKb` | {'int': 7801} |
| `kind` | {'str': 7801} |
| `memAvailableKb` | {'int': 7801} |
| `memTotalKb` | {'int': 7801} |
| `otherPssKb` | {'int': 7801} |
| `processes` | {'int': 7801} |
| `pssFallbackProcesses` | {'int': 7801} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
