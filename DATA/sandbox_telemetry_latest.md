# sandbox_telemetry_parse — 2026-11-29 10:19:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1342660 lines=2974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2966 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2966} |
| `chromeGpuPssKb` | {'int': 2966} |
| `chromeOtherPssKb` | {'int': 2966} |
| `chromeProcesses` | {'int': 2966} |
| `chromeProfiles` | {'int': 2966} |
| `chromeRendererMaxPssKb` | {'int': 2966} |
| `chromeRendererPssKb` | {'int': 2966} |
| `chromeRenderers` | {'int': 2966} |
| `chromeTabs` | {'int': 2966} |
| `chromeTabsProbedProfiles` | {'int': 2966} |
| `chromeUtilityPssKb` | {'int': 2966} |
| `desktopPssKb` | {'int': 2966} |
| `hostPssKb` | {'int': 2966} |
| `kind` | {'str': 2966} |
| `memAvailableKb` | {'int': 2966} |
| `memTotalKb` | {'int': 2966} |
| `otherPssKb` | {'int': 2966} |
| `processes` | {'int': 2966} |
| `pssFallbackProcesses` | {'int': 2966} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
