# sandbox_telemetry_parse — 2026-12-04 01:13:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=667044 lines=1483
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1473 |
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
| `chromeBrowserPssKb` | {'int': 1473} |
| `chromeGpuPssKb` | {'int': 1473} |
| `chromeOtherPssKb` | {'int': 1473} |
| `chromeProcesses` | {'int': 1473} |
| `chromeProfiles` | {'int': 1473} |
| `chromeRendererMaxPssKb` | {'int': 1473} |
| `chromeRendererPssKb` | {'int': 1473} |
| `chromeRenderers` | {'int': 1473} |
| `chromeTabs` | {'int': 1473} |
| `chromeTabsProbedProfiles` | {'int': 1473} |
| `chromeUtilityPssKb` | {'int': 1473} |
| `desktopPssKb` | {'int': 1473} |
| `hostPssKb` | {'int': 1473} |
| `kind` | {'str': 1473} |
| `memAvailableKb` | {'int': 1473} |
| `memTotalKb` | {'int': 1473} |
| `otherPssKb` | {'int': 1473} |
| `processes` | {'int': 1473} |
| `pssFallbackProcesses` | {'int': 1473} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
