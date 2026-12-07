# sandbox_telemetry_parse — 2026-12-07 22:49:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2456990 lines=5441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5429 |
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
| `chromeBrowserPssKb` | {'int': 5429} |
| `chromeGpuPssKb` | {'int': 5429} |
| `chromeOtherPssKb` | {'int': 5429} |
| `chromeProcesses` | {'int': 5429} |
| `chromeProfiles` | {'int': 5429} |
| `chromeRendererMaxPssKb` | {'int': 5429} |
| `chromeRendererPssKb` | {'int': 5429} |
| `chromeRenderers` | {'int': 5429} |
| `chromeTabs` | {'int': 5429} |
| `chromeTabsProbedProfiles` | {'int': 5429} |
| `chromeUtilityPssKb` | {'int': 5429} |
| `desktopPssKb` | {'int': 5429} |
| `hostPssKb` | {'int': 5429} |
| `kind` | {'str': 5429} |
| `memAvailableKb` | {'int': 5429} |
| `memTotalKb` | {'int': 5429} |
| `otherPssKb` | {'int': 5429} |
| `processes` | {'int': 5429} |
| `pssFallbackProcesses` | {'int': 5429} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
