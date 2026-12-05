# sandbox_telemetry_parse — 2026-12-05 07:37:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1238770 lines=2749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2737 |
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
| `chromeBrowserPssKb` | {'int': 2737} |
| `chromeGpuPssKb` | {'int': 2737} |
| `chromeOtherPssKb` | {'int': 2737} |
| `chromeProcesses` | {'int': 2737} |
| `chromeProfiles` | {'int': 2737} |
| `chromeRendererMaxPssKb` | {'int': 2737} |
| `chromeRendererPssKb` | {'int': 2737} |
| `chromeRenderers` | {'int': 2737} |
| `chromeTabs` | {'int': 2737} |
| `chromeTabsProbedProfiles` | {'int': 2737} |
| `chromeUtilityPssKb` | {'int': 2737} |
| `desktopPssKb` | {'int': 2737} |
| `hostPssKb` | {'int': 2737} |
| `kind` | {'str': 2737} |
| `memAvailableKb` | {'int': 2737} |
| `memTotalKb` | {'int': 2737} |
| `otherPssKb` | {'int': 2737} |
| `processes` | {'int': 2737} |
| `pssFallbackProcesses` | {'int': 2737} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
