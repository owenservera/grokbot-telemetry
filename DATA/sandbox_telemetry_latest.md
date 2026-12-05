# sandbox_telemetry_parse — 2026-12-05 12:35:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1321055 lines=2931
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2919 |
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
| `chromeBrowserPssKb` | {'int': 2919} |
| `chromeGpuPssKb` | {'int': 2919} |
| `chromeOtherPssKb` | {'int': 2919} |
| `chromeProcesses` | {'int': 2919} |
| `chromeProfiles` | {'int': 2919} |
| `chromeRendererMaxPssKb` | {'int': 2919} |
| `chromeRendererPssKb` | {'int': 2919} |
| `chromeRenderers` | {'int': 2919} |
| `chromeTabs` | {'int': 2919} |
| `chromeTabsProbedProfiles` | {'int': 2919} |
| `chromeUtilityPssKb` | {'int': 2919} |
| `desktopPssKb` | {'int': 2919} |
| `hostPssKb` | {'int': 2919} |
| `kind` | {'str': 2919} |
| `memAvailableKb` | {'int': 2919} |
| `memTotalKb` | {'int': 2919} |
| `otherPssKb` | {'int': 2919} |
| `processes` | {'int': 2919} |
| `pssFallbackProcesses` | {'int': 2919} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
