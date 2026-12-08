# sandbox_telemetry_parse — 2026-12-08 02:54:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2549809 lines=5646
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5634 |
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
| `chromeBrowserPssKb` | {'int': 5634} |
| `chromeGpuPssKb` | {'int': 5634} |
| `chromeOtherPssKb` | {'int': 5634} |
| `chromeProcesses` | {'int': 5634} |
| `chromeProfiles` | {'int': 5634} |
| `chromeRendererMaxPssKb` | {'int': 5634} |
| `chromeRendererPssKb` | {'int': 5634} |
| `chromeRenderers` | {'int': 5634} |
| `chromeTabs` | {'int': 5634} |
| `chromeTabsProbedProfiles` | {'int': 5634} |
| `chromeUtilityPssKb` | {'int': 5634} |
| `desktopPssKb` | {'int': 5634} |
| `hostPssKb` | {'int': 5634} |
| `kind` | {'str': 5634} |
| `memAvailableKb` | {'int': 5634} |
| `memTotalKb` | {'int': 5634} |
| `otherPssKb` | {'int': 5634} |
| `processes` | {'int': 5634} |
| `pssFallbackProcesses` | {'int': 5634} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
