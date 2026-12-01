# sandbox_telemetry_parse — 2026-12-01 20:47:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2466966 lines=5461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5451 |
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
| `chromeBrowserPssKb` | {'int': 5451} |
| `chromeGpuPssKb` | {'int': 5451} |
| `chromeOtherPssKb` | {'int': 5451} |
| `chromeProcesses` | {'int': 5451} |
| `chromeProfiles` | {'int': 5451} |
| `chromeRendererMaxPssKb` | {'int': 5451} |
| `chromeRendererPssKb` | {'int': 5451} |
| `chromeRenderers` | {'int': 5451} |
| `chromeTabs` | {'int': 5451} |
| `chromeTabsProbedProfiles` | {'int': 5451} |
| `chromeUtilityPssKb` | {'int': 5451} |
| `desktopPssKb` | {'int': 5451} |
| `hostPssKb` | {'int': 5451} |
| `kind` | {'str': 5451} |
| `memAvailableKb` | {'int': 5451} |
| `memTotalKb` | {'int': 5451} |
| `otherPssKb` | {'int': 5451} |
| `processes` | {'int': 5451} |
| `pssFallbackProcesses` | {'int': 5451} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
