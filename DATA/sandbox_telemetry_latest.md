# sandbox_telemetry_parse — 2026-12-07 23:44:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2476004 lines=5483
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5471 |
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
| `chromeBrowserPssKb` | {'int': 5471} |
| `chromeGpuPssKb` | {'int': 5471} |
| `chromeOtherPssKb` | {'int': 5471} |
| `chromeProcesses` | {'int': 5471} |
| `chromeProfiles` | {'int': 5471} |
| `chromeRendererMaxPssKb` | {'int': 5471} |
| `chromeRendererPssKb` | {'int': 5471} |
| `chromeRenderers` | {'int': 5471} |
| `chromeTabs` | {'int': 5471} |
| `chromeTabsProbedProfiles` | {'int': 5471} |
| `chromeUtilityPssKb` | {'int': 5471} |
| `desktopPssKb` | {'int': 5471} |
| `hostPssKb` | {'int': 5471} |
| `kind` | {'str': 5471} |
| `memAvailableKb` | {'int': 5471} |
| `memTotalKb` | {'int': 5471} |
| `otherPssKb` | {'int': 5471} |
| `processes` | {'int': 5471} |
| `pssFallbackProcesses` | {'int': 5471} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
