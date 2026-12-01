# sandbox_telemetry_parse — 2026-12-01 21:40:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2480530 lines=5491
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5481 |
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
| `chromeBrowserPssKb` | {'int': 5481} |
| `chromeGpuPssKb` | {'int': 5481} |
| `chromeOtherPssKb` | {'int': 5481} |
| `chromeProcesses` | {'int': 5481} |
| `chromeProfiles` | {'int': 5481} |
| `chromeRendererMaxPssKb` | {'int': 5481} |
| `chromeRendererPssKb` | {'int': 5481} |
| `chromeRenderers` | {'int': 5481} |
| `chromeTabs` | {'int': 5481} |
| `chromeTabsProbedProfiles` | {'int': 5481} |
| `chromeUtilityPssKb` | {'int': 5481} |
| `desktopPssKb` | {'int': 5481} |
| `hostPssKb` | {'int': 5481} |
| `kind` | {'str': 5481} |
| `memAvailableKb` | {'int': 5481} |
| `memTotalKb` | {'int': 5481} |
| `otherPssKb` | {'int': 5481} |
| `processes` | {'int': 5481} |
| `pssFallbackProcesses` | {'int': 5481} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
