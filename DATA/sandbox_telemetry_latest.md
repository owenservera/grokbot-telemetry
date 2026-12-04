# sandbox_telemetry_parse — 2026-12-04 08:35:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=806473 lines=1793
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1781 |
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
| `chromeBrowserPssKb` | {'int': 1781} |
| `chromeGpuPssKb` | {'int': 1781} |
| `chromeOtherPssKb` | {'int': 1781} |
| `chromeProcesses` | {'int': 1781} |
| `chromeProfiles` | {'int': 1781} |
| `chromeRendererMaxPssKb` | {'int': 1781} |
| `chromeRendererPssKb` | {'int': 1781} |
| `chromeRenderers` | {'int': 1781} |
| `chromeTabs` | {'int': 1781} |
| `chromeTabsProbedProfiles` | {'int': 1781} |
| `chromeUtilityPssKb` | {'int': 1781} |
| `desktopPssKb` | {'int': 1781} |
| `hostPssKb` | {'int': 1781} |
| `kind` | {'str': 1781} |
| `memAvailableKb` | {'int': 1781} |
| `memTotalKb` | {'int': 1781} |
| `otherPssKb` | {'int': 1781} |
| `processes` | {'int': 1781} |
| `pssFallbackProcesses` | {'int': 1781} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
