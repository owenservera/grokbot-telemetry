# sandbox_telemetry_parse — 2026-12-07 19:18:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2391308 lines=5296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5284 |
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
| `chromeBrowserPssKb` | {'int': 5284} |
| `chromeGpuPssKb` | {'int': 5284} |
| `chromeOtherPssKb` | {'int': 5284} |
| `chromeProcesses` | {'int': 5284} |
| `chromeProfiles` | {'int': 5284} |
| `chromeRendererMaxPssKb` | {'int': 5284} |
| `chromeRendererPssKb` | {'int': 5284} |
| `chromeRenderers` | {'int': 5284} |
| `chromeTabs` | {'int': 5284} |
| `chromeTabsProbedProfiles` | {'int': 5284} |
| `chromeUtilityPssKb` | {'int': 5284} |
| `desktopPssKb` | {'int': 5284} |
| `hostPssKb` | {'int': 5284} |
| `kind` | {'str': 5284} |
| `memAvailableKb` | {'int': 5284} |
| `memTotalKb` | {'int': 5284} |
| `otherPssKb` | {'int': 5284} |
| `processes` | {'int': 5284} |
| `pssFallbackProcesses` | {'int': 5284} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
