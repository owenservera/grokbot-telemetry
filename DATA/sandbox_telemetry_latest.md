# sandbox_telemetry_parse — 2026-12-01 15:58:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2380868 lines=5269
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5261 |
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
| `chromeBrowserPssKb` | {'int': 5261} |
| `chromeGpuPssKb` | {'int': 5261} |
| `chromeOtherPssKb` | {'int': 5261} |
| `chromeProcesses` | {'int': 5261} |
| `chromeProfiles` | {'int': 5261} |
| `chromeRendererMaxPssKb` | {'int': 5261} |
| `chromeRendererPssKb` | {'int': 5261} |
| `chromeRenderers` | {'int': 5261} |
| `chromeTabs` | {'int': 5261} |
| `chromeTabsProbedProfiles` | {'int': 5261} |
| `chromeUtilityPssKb` | {'int': 5261} |
| `desktopPssKb` | {'int': 5261} |
| `hostPssKb` | {'int': 5261} |
| `kind` | {'str': 5261} |
| `memAvailableKb` | {'int': 5261} |
| `memTotalKb` | {'int': 5261} |
| `otherPssKb` | {'int': 5261} |
| `processes` | {'int': 5261} |
| `pssFallbackProcesses` | {'int': 5261} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
