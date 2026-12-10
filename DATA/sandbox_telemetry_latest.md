# sandbox_telemetry_parse — 2026-12-10 11:16:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3681715 lines=8151
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8135 |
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
| `chromeBrowserPssKb` | {'int': 8135} |
| `chromeGpuPssKb` | {'int': 8135} |
| `chromeOtherPssKb` | {'int': 8135} |
| `chromeProcesses` | {'int': 8135} |
| `chromeProfiles` | {'int': 8135} |
| `chromeRendererMaxPssKb` | {'int': 8135} |
| `chromeRendererPssKb` | {'int': 8135} |
| `chromeRenderers` | {'int': 8135} |
| `chromeTabs` | {'int': 8135} |
| `chromeTabsProbedProfiles` | {'int': 8135} |
| `chromeUtilityPssKb` | {'int': 8135} |
| `desktopPssKb` | {'int': 8135} |
| `hostPssKb` | {'int': 8135} |
| `kind` | {'str': 8135} |
| `memAvailableKb` | {'int': 8135} |
| `memTotalKb` | {'int': 8135} |
| `otherPssKb` | {'int': 8135} |
| `processes` | {'int': 8135} |
| `pssFallbackProcesses` | {'int': 8135} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
