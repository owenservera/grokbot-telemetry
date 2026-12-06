# sandbox_telemetry_parse — 2026-12-06 23:44:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1993250 lines=4417
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4405 |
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
| `chromeBrowserPssKb` | {'int': 4405} |
| `chromeGpuPssKb` | {'int': 4405} |
| `chromeOtherPssKb` | {'int': 4405} |
| `chromeProcesses` | {'int': 4405} |
| `chromeProfiles` | {'int': 4405} |
| `chromeRendererMaxPssKb` | {'int': 4405} |
| `chromeRendererPssKb` | {'int': 4405} |
| `chromeRenderers` | {'int': 4405} |
| `chromeTabs` | {'int': 4405} |
| `chromeTabsProbedProfiles` | {'int': 4405} |
| `chromeUtilityPssKb` | {'int': 4405} |
| `desktopPssKb` | {'int': 4405} |
| `hostPssKb` | {'int': 4405} |
| `kind` | {'str': 4405} |
| `memAvailableKb` | {'int': 4405} |
| `memTotalKb` | {'int': 4405} |
| `otherPssKb` | {'int': 4405} |
| `processes` | {'int': 4405} |
| `pssFallbackProcesses` | {'int': 4405} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
