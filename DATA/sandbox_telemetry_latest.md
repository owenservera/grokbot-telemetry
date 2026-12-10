# sandbox_telemetry_parse — 2026-12-10 08:13:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3621026 lines=8017
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8001 |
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
| `chromeBrowserPssKb` | {'int': 8001} |
| `chromeGpuPssKb` | {'int': 8001} |
| `chromeOtherPssKb` | {'int': 8001} |
| `chromeProcesses` | {'int': 8001} |
| `chromeProfiles` | {'int': 8001} |
| `chromeRendererMaxPssKb` | {'int': 8001} |
| `chromeRendererPssKb` | {'int': 8001} |
| `chromeRenderers` | {'int': 8001} |
| `chromeTabs` | {'int': 8001} |
| `chromeTabsProbedProfiles` | {'int': 8001} |
| `chromeUtilityPssKb` | {'int': 8001} |
| `desktopPssKb` | {'int': 8001} |
| `hostPssKb` | {'int': 8001} |
| `kind` | {'str': 8001} |
| `memAvailableKb` | {'int': 8001} |
| `memTotalKb` | {'int': 8001} |
| `otherPssKb` | {'int': 8001} |
| `processes` | {'int': 8001} |
| `pssFallbackProcesses` | {'int': 8001} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
