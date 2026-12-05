# sandbox_telemetry_parse — 2026-12-05 21:34:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1486132 lines=3296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3284 |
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
| `chromeBrowserPssKb` | {'int': 3284} |
| `chromeGpuPssKb` | {'int': 3284} |
| `chromeOtherPssKb` | {'int': 3284} |
| `chromeProcesses` | {'int': 3284} |
| `chromeProfiles` | {'int': 3284} |
| `chromeRendererMaxPssKb` | {'int': 3284} |
| `chromeRendererPssKb` | {'int': 3284} |
| `chromeRenderers` | {'int': 3284} |
| `chromeTabs` | {'int': 3284} |
| `chromeTabsProbedProfiles` | {'int': 3284} |
| `chromeUtilityPssKb` | {'int': 3284} |
| `desktopPssKb` | {'int': 3284} |
| `hostPssKb` | {'int': 3284} |
| `kind` | {'str': 3284} |
| `memAvailableKb` | {'int': 3284} |
| `memTotalKb` | {'int': 3284} |
| `otherPssKb` | {'int': 3284} |
| `processes` | {'int': 3284} |
| `pssFallbackProcesses` | {'int': 3284} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
