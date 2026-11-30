# sandbox_telemetry_parse — 2026-11-30 22:28:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2051672 lines=4541
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4533 |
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
| `chromeBrowserPssKb` | {'int': 4533} |
| `chromeGpuPssKb` | {'int': 4533} |
| `chromeOtherPssKb` | {'int': 4533} |
| `chromeProcesses` | {'int': 4533} |
| `chromeProfiles` | {'int': 4533} |
| `chromeRendererMaxPssKb` | {'int': 4533} |
| `chromeRendererPssKb` | {'int': 4533} |
| `chromeRenderers` | {'int': 4533} |
| `chromeTabs` | {'int': 4533} |
| `chromeTabsProbedProfiles` | {'int': 4533} |
| `chromeUtilityPssKb` | {'int': 4533} |
| `desktopPssKb` | {'int': 4533} |
| `hostPssKb` | {'int': 4533} |
| `kind` | {'str': 4533} |
| `memAvailableKb` | {'int': 4533} |
| `memTotalKb` | {'int': 4533} |
| `otherPssKb` | {'int': 4533} |
| `processes` | {'int': 4533} |
| `pssFallbackProcesses` | {'int': 4533} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
