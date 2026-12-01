# sandbox_telemetry_parse — 2026-12-01 23:02:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2504035 lines=5543
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5533 |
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
| `chromeBrowserPssKb` | {'int': 5533} |
| `chromeGpuPssKb` | {'int': 5533} |
| `chromeOtherPssKb` | {'int': 5533} |
| `chromeProcesses` | {'int': 5533} |
| `chromeProfiles` | {'int': 5533} |
| `chromeRendererMaxPssKb` | {'int': 5533} |
| `chromeRendererPssKb` | {'int': 5533} |
| `chromeRenderers` | {'int': 5533} |
| `chromeTabs` | {'int': 5533} |
| `chromeTabsProbedProfiles` | {'int': 5533} |
| `chromeUtilityPssKb` | {'int': 5533} |
| `desktopPssKb` | {'int': 5533} |
| `hostPssKb` | {'int': 5533} |
| `kind` | {'str': 5533} |
| `memAvailableKb` | {'int': 5533} |
| `memTotalKb` | {'int': 5533} |
| `otherPssKb` | {'int': 5533} |
| `processes` | {'int': 5533} |
| `pssFallbackProcesses` | {'int': 5533} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
