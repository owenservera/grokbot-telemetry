# sandbox_telemetry_parse — 2026-12-01 10:40:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2276409 lines=5038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5030 |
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
| `chromeBrowserPssKb` | {'int': 5030} |
| `chromeGpuPssKb` | {'int': 5030} |
| `chromeOtherPssKb` | {'int': 5030} |
| `chromeProcesses` | {'int': 5030} |
| `chromeProfiles` | {'int': 5030} |
| `chromeRendererMaxPssKb` | {'int': 5030} |
| `chromeRendererPssKb` | {'int': 5030} |
| `chromeRenderers` | {'int': 5030} |
| `chromeTabs` | {'int': 5030} |
| `chromeTabsProbedProfiles` | {'int': 5030} |
| `chromeUtilityPssKb` | {'int': 5030} |
| `desktopPssKb` | {'int': 5030} |
| `hostPssKb` | {'int': 5030} |
| `kind` | {'str': 5030} |
| `memAvailableKb` | {'int': 5030} |
| `memTotalKb` | {'int': 5030} |
| `otherPssKb` | {'int': 5030} |
| `processes` | {'int': 5030} |
| `pssFallbackProcesses` | {'int': 5030} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
