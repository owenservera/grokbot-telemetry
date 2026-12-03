# sandbox_telemetry_parse — 2026-12-03 23:33:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=636296 lines=1415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1405 |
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
| `chromeBrowserPssKb` | {'int': 1405} |
| `chromeGpuPssKb` | {'int': 1405} |
| `chromeOtherPssKb` | {'int': 1405} |
| `chromeProcesses` | {'int': 1405} |
| `chromeProfiles` | {'int': 1405} |
| `chromeRendererMaxPssKb` | {'int': 1405} |
| `chromeRendererPssKb` | {'int': 1405} |
| `chromeRenderers` | {'int': 1405} |
| `chromeTabs` | {'int': 1405} |
| `chromeTabsProbedProfiles` | {'int': 1405} |
| `chromeUtilityPssKb` | {'int': 1405} |
| `desktopPssKb` | {'int': 1405} |
| `hostPssKb` | {'int': 1405} |
| `kind` | {'str': 1405} |
| `memAvailableKb` | {'int': 1405} |
| `memTotalKb` | {'int': 1405} |
| `otherPssKb` | {'int': 1405} |
| `processes` | {'int': 1405} |
| `pssFallbackProcesses` | {'int': 1405} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
