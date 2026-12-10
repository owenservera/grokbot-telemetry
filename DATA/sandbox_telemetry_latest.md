# sandbox_telemetry_parse — 2026-12-10 04:30:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3540007 lines=7838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7822 |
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
| `chromeBrowserPssKb` | {'int': 7822} |
| `chromeGpuPssKb` | {'int': 7822} |
| `chromeOtherPssKb` | {'int': 7822} |
| `chromeProcesses` | {'int': 7822} |
| `chromeProfiles` | {'int': 7822} |
| `chromeRendererMaxPssKb` | {'int': 7822} |
| `chromeRendererPssKb` | {'int': 7822} |
| `chromeRenderers` | {'int': 7822} |
| `chromeTabs` | {'int': 7822} |
| `chromeTabsProbedProfiles` | {'int': 7822} |
| `chromeUtilityPssKb` | {'int': 7822} |
| `desktopPssKb` | {'int': 7822} |
| `hostPssKb` | {'int': 7822} |
| `kind` | {'str': 7822} |
| `memAvailableKb` | {'int': 7822} |
| `memTotalKb` | {'int': 7822} |
| `otherPssKb` | {'int': 7822} |
| `processes` | {'int': 7822} |
| `pssFallbackProcesses` | {'int': 7822} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
