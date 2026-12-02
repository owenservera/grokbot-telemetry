# sandbox_telemetry_parse — 2026-12-02 06:08:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2646030 lines=5857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5847 |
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
| `chromeBrowserPssKb` | {'int': 5847} |
| `chromeGpuPssKb` | {'int': 5847} |
| `chromeOtherPssKb` | {'int': 5847} |
| `chromeProcesses` | {'int': 5847} |
| `chromeProfiles` | {'int': 5847} |
| `chromeRendererMaxPssKb` | {'int': 5847} |
| `chromeRendererPssKb` | {'int': 5847} |
| `chromeRenderers` | {'int': 5847} |
| `chromeTabs` | {'int': 5847} |
| `chromeTabsProbedProfiles` | {'int': 5847} |
| `chromeUtilityPssKb` | {'int': 5847} |
| `desktopPssKb` | {'int': 5847} |
| `hostPssKb` | {'int': 5847} |
| `kind` | {'str': 5847} |
| `memAvailableKb` | {'int': 5847} |
| `memTotalKb` | {'int': 5847} |
| `otherPssKb` | {'int': 5847} |
| `processes` | {'int': 5847} |
| `pssFallbackProcesses` | {'int': 5847} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
