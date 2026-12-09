# sandbox_telemetry_parse — 2026-12-09 23:53:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3442332 lines=7622
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7606 |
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
| `chromeBrowserPssKb` | {'int': 7606} |
| `chromeGpuPssKb` | {'int': 7606} |
| `chromeOtherPssKb` | {'int': 7606} |
| `chromeProcesses` | {'int': 7606} |
| `chromeProfiles` | {'int': 7606} |
| `chromeRendererMaxPssKb` | {'int': 7606} |
| `chromeRendererPssKb` | {'int': 7606} |
| `chromeRenderers` | {'int': 7606} |
| `chromeTabs` | {'int': 7606} |
| `chromeTabsProbedProfiles` | {'int': 7606} |
| `chromeUtilityPssKb` | {'int': 7606} |
| `desktopPssKb` | {'int': 7606} |
| `hostPssKb` | {'int': 7606} |
| `kind` | {'str': 7606} |
| `memAvailableKb` | {'int': 7606} |
| `memTotalKb` | {'int': 7606} |
| `otherPssKb` | {'int': 7606} |
| `processes` | {'int': 7606} |
| `pssFallbackProcesses` | {'int': 7606} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
