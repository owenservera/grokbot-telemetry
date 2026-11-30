# sandbox_telemetry_parse — 2026-11-30 17:39:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1968005 lines=4356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4348 |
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
| `chromeBrowserPssKb` | {'int': 4348} |
| `chromeGpuPssKb` | {'int': 4348} |
| `chromeOtherPssKb` | {'int': 4348} |
| `chromeProcesses` | {'int': 4348} |
| `chromeProfiles` | {'int': 4348} |
| `chromeRendererMaxPssKb` | {'int': 4348} |
| `chromeRendererPssKb` | {'int': 4348} |
| `chromeRenderers` | {'int': 4348} |
| `chromeTabs` | {'int': 4348} |
| `chromeTabsProbedProfiles` | {'int': 4348} |
| `chromeUtilityPssKb` | {'int': 4348} |
| `desktopPssKb` | {'int': 4348} |
| `hostPssKb` | {'int': 4348} |
| `kind` | {'str': 4348} |
| `memAvailableKb` | {'int': 4348} |
| `memTotalKb` | {'int': 4348} |
| `otherPssKb` | {'int': 4348} |
| `processes` | {'int': 4348} |
| `pssFallbackProcesses` | {'int': 4348} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
