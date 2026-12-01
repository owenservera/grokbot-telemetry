# sandbox_telemetry_parse — 2026-12-01 17:53:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2415879 lines=5348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5338 |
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
| `chromeBrowserPssKb` | {'int': 5338} |
| `chromeGpuPssKb` | {'int': 5338} |
| `chromeOtherPssKb` | {'int': 5338} |
| `chromeProcesses` | {'int': 5338} |
| `chromeProfiles` | {'int': 5338} |
| `chromeRendererMaxPssKb` | {'int': 5338} |
| `chromeRendererPssKb` | {'int': 5338} |
| `chromeRenderers` | {'int': 5338} |
| `chromeTabs` | {'int': 5338} |
| `chromeTabsProbedProfiles` | {'int': 5338} |
| `chromeUtilityPssKb` | {'int': 5338} |
| `desktopPssKb` | {'int': 5338} |
| `hostPssKb` | {'int': 5338} |
| `kind` | {'str': 5338} |
| `memAvailableKb` | {'int': 5338} |
| `memTotalKb` | {'int': 5338} |
| `otherPssKb` | {'int': 5338} |
| `processes` | {'int': 5338} |
| `pssFallbackProcesses` | {'int': 5338} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
