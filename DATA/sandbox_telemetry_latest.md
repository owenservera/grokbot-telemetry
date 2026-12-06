# sandbox_telemetry_parse — 2026-12-06 10:36:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1731256 lines=3838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3826 |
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
| `chromeBrowserPssKb` | {'int': 3826} |
| `chromeGpuPssKb` | {'int': 3826} |
| `chromeOtherPssKb` | {'int': 3826} |
| `chromeProcesses` | {'int': 3826} |
| `chromeProfiles` | {'int': 3826} |
| `chromeRendererMaxPssKb` | {'int': 3826} |
| `chromeRendererPssKb` | {'int': 3826} |
| `chromeRenderers` | {'int': 3826} |
| `chromeTabs` | {'int': 3826} |
| `chromeTabsProbedProfiles` | {'int': 3826} |
| `chromeUtilityPssKb` | {'int': 3826} |
| `desktopPssKb` | {'int': 3826} |
| `hostPssKb` | {'int': 3826} |
| `kind` | {'str': 3826} |
| `memAvailableKb` | {'int': 3826} |
| `memTotalKb` | {'int': 3826} |
| `otherPssKb` | {'int': 3826} |
| `processes` | {'int': 3826} |
| `pssFallbackProcesses` | {'int': 3826} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
