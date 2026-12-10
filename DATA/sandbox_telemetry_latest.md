# sandbox_telemetry_parse — 2026-12-10 21:33:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3893368 lines=8620
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8602 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8602} |
| `chromeGpuPssKb` | {'int': 8602} |
| `chromeOtherPssKb` | {'int': 8602} |
| `chromeProcesses` | {'int': 8602} |
| `chromeProfiles` | {'int': 8602} |
| `chromeRendererMaxPssKb` | {'int': 8602} |
| `chromeRendererPssKb` | {'int': 8602} |
| `chromeRenderers` | {'int': 8602} |
| `chromeTabs` | {'int': 8602} |
| `chromeTabsProbedProfiles` | {'int': 8602} |
| `chromeUtilityPssKb` | {'int': 8602} |
| `desktopPssKb` | {'int': 8602} |
| `hostPssKb` | {'int': 8602} |
| `kind` | {'str': 8602} |
| `memAvailableKb` | {'int': 8602} |
| `memTotalKb` | {'int': 8602} |
| `otherPssKb` | {'int': 8602} |
| `processes` | {'int': 8602} |
| `pssFallbackProcesses` | {'int': 8602} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
