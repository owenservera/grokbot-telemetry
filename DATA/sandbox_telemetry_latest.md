# sandbox_telemetry_parse — 2026-12-07 23:33:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2472383 lines=5475
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5463 |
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
| `chromeBrowserPssKb` | {'int': 5463} |
| `chromeGpuPssKb` | {'int': 5463} |
| `chromeOtherPssKb` | {'int': 5463} |
| `chromeProcesses` | {'int': 5463} |
| `chromeProfiles` | {'int': 5463} |
| `chromeRendererMaxPssKb` | {'int': 5463} |
| `chromeRendererPssKb` | {'int': 5463} |
| `chromeRenderers` | {'int': 5463} |
| `chromeTabs` | {'int': 5463} |
| `chromeTabsProbedProfiles` | {'int': 5463} |
| `chromeUtilityPssKb` | {'int': 5463} |
| `desktopPssKb` | {'int': 5463} |
| `hostPssKb` | {'int': 5463} |
| `kind` | {'str': 5463} |
| `memAvailableKb` | {'int': 5463} |
| `memTotalKb` | {'int': 5463} |
| `otherPssKb` | {'int': 5463} |
| `processes` | {'int': 5463} |
| `pssFallbackProcesses` | {'int': 5463} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
