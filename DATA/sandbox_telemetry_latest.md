# sandbox_telemetry_parse — 2026-12-07 15:55:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2323847 lines=5147
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5135 |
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
| `chromeBrowserPssKb` | {'int': 5135} |
| `chromeGpuPssKb` | {'int': 5135} |
| `chromeOtherPssKb` | {'int': 5135} |
| `chromeProcesses` | {'int': 5135} |
| `chromeProfiles` | {'int': 5135} |
| `chromeRendererMaxPssKb` | {'int': 5135} |
| `chromeRendererPssKb` | {'int': 5135} |
| `chromeRenderers` | {'int': 5135} |
| `chromeTabs` | {'int': 5135} |
| `chromeTabsProbedProfiles` | {'int': 5135} |
| `chromeUtilityPssKb` | {'int': 5135} |
| `desktopPssKb` | {'int': 5135} |
| `hostPssKb` | {'int': 5135} |
| `kind` | {'str': 5135} |
| `memAvailableKb` | {'int': 5135} |
| `memTotalKb` | {'int': 5135} |
| `otherPssKb` | {'int': 5135} |
| `processes` | {'int': 5135} |
| `pssFallbackProcesses` | {'int': 5135} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
