# sandbox_telemetry_parse — 2026-12-01 23:21:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2512642 lines=5562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5552 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5552} |
| `chromeGpuPssKb` | {'int': 5552} |
| `chromeOtherPssKb` | {'int': 5552} |
| `chromeProcesses` | {'int': 5552} |
| `chromeProfiles` | {'int': 5552} |
| `chromeRendererMaxPssKb` | {'int': 5552} |
| `chromeRendererPssKb` | {'int': 5552} |
| `chromeRenderers` | {'int': 5552} |
| `chromeTabs` | {'int': 5552} |
| `chromeTabsProbedProfiles` | {'int': 5552} |
| `chromeUtilityPssKb` | {'int': 5552} |
| `desktopPssKb` | {'int': 5552} |
| `hostPssKb` | {'int': 5552} |
| `kind` | {'str': 5552} |
| `memAvailableKb` | {'int': 5552} |
| `memTotalKb` | {'int': 5552} |
| `otherPssKb` | {'int': 5552} |
| `processes` | {'int': 5552} |
| `pssFallbackProcesses` | {'int': 5552} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
