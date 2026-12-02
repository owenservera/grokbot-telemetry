# sandbox_telemetry_parse — 2026-12-02 09:18:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2707525 lines=5993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5983 |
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
| `chromeBrowserPssKb` | {'int': 5983} |
| `chromeGpuPssKb` | {'int': 5983} |
| `chromeOtherPssKb` | {'int': 5983} |
| `chromeProcesses` | {'int': 5983} |
| `chromeProfiles` | {'int': 5983} |
| `chromeRendererMaxPssKb` | {'int': 5983} |
| `chromeRendererPssKb` | {'int': 5983} |
| `chromeRenderers` | {'int': 5983} |
| `chromeTabs` | {'int': 5983} |
| `chromeTabsProbedProfiles` | {'int': 5983} |
| `chromeUtilityPssKb` | {'int': 5983} |
| `desktopPssKb` | {'int': 5983} |
| `hostPssKb` | {'int': 5983} |
| `kind` | {'str': 5983} |
| `memAvailableKb` | {'int': 5983} |
| `memTotalKb` | {'int': 5983} |
| `otherPssKb` | {'int': 5983} |
| `processes` | {'int': 5983} |
| `pssFallbackProcesses` | {'int': 5983} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
